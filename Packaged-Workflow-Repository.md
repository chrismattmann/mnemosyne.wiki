# Packaged Workflow Repository

> **Mnemosyne** is the continuation of Apache OODT, which the Apache Software
> Foundation retired to the [Attic](https://attic.apache.org/projects/oodt.html)
> in April 2023. *Apache OODT* is the legacy name. Technical identifiers such as
> `org.apache.oodt.*` class names are unchanged in the software and are correct
> as written.

`PackagedWorkflowRepository` is the workflow repository behind the queue-based
engine. It reads the Workflow2 — "WEngine" — XML dialect, in which workflows
nest inside one another, and hands the engine a model it can actually run.

The important thing to understand about it is in the second half of this page:
**it does not hand back the workflows you wrote.** It rewrites them. A workflow
nested inside another comes back as a redirect; a parallel workflow comes back
as several separate workflows and disappears itself. That is by design, and it
is the reason this class sits at the seam between the repository layer and the
`WorkflowProcessor` machinery rather than cleanly on one side of it.

## When you would use it

| | `XMLWorkflowRepository` | `PackagedWorkflowRepository` |
|---|---|---|
| Files | fixed names: `tasks.xml`, `conditions.xml`, `events.xml` | any file in a directory |
| Workflow shape | flat list of tasks | workflows nest to any depth |
| Execution | sequential | `sequential` and `parallel` |
| Events | declared in `events.xml` | every workflow id is an event |
| Engine | `ThreadPoolWorkflowEngine` | `PrioritizedQueueBasedWorkflowEngine` |

Select it by pointing the repository factory at it and giving it a directory:

```properties
workflow.repo.factory=org.apache.oodt.cas.workflow.repository.PackagedWorkflowRepositoryFactory
org.apache.oodt.cas.workflow.wengine.packagedRepo.dir.path=/path/to/policy/wengine
```

Every file in that directory is parsed. There are no reserved filenames, and
definitions in one file may be referenced from another.

## The dialect

Four element types, and the element **name** is what decides how a node runs:

- `sequential` — children run in order
- `parallel` — children run at once
- `task` — a unit of work, with a `class` implementing `WorkflowTaskInstance`
- `condition` — a guard, with a `class` implementing `WorkflowConditionInstance`

An element with an `id` is a **definition**. An element with an `id-ref` is a
**reference** to one, resolved across every parsed file. So the common shape is
a block of reusable task and condition definitions, plus a small workflow that
wires them together:

```xml
<cas:workflows xmlns:cas="http://oodt.jpl.nasa.gov/2.0/cas">

  <parallel id="urn:oodt:TestParallel" name="TestParallel">
    <sequential id="urn:oodt:SayHelloAndGoodBye" name="HelloGoodbye">
      <task id-ref="urn:oodt:HelloWorld"/>
      <task id-ref="urn:oodt:GoodbyeWorld"/>
    </sequential>
    <conditions>
      <condition id-ref="urn:oodt:TimeoutCondition"/>
    </conditions>
    <task id-ref="urn:oodt:IntensiveTask"/>
  </parallel>

  <task id="urn:oodt:HelloWorld" name="Hello World"
        class="org.apache.oodt.cas.workflow.examples.HelloWorld">
    <conditions>
      <condition id-ref="urn:oodt:TrueCondition"/>
    </conditions>
    <configuration>
      <property name="Person" value="Chris"/>
    </configuration>
  </task>

  <condition id="urn:oodt:TrueCondition" name="True Condition"
             class="org.apache.oodt.cas.workflow.examples.TrueCondition"/>

</cas:workflows>
```

### Attributes

| Attribute | On | Meaning |
|---|---|---|
| `id` | any | Declares a definition. Generated if absent and no `id-ref`. |
| `id-ref` | any | References a definition in any parsed file. |
| `name` | any | Display name. Falls back to the id. |
| `class` | `task`, `condition` | The implementation to instantiate. |
| `timeout` | `condition` | Seconds before the condition is abandoned. `-1` for none. |
| `optional` | `condition` | Failure does not fail the workflow. |
| `excused` | workflow | Comma-separated child ids whose failure is tolerated. |
| `min` | workflow | Minimum children that must succeed. |
| `p:*` | any | Folded into the static metadata for that element and below. |

**`execution` is decorative.** `Graph` reads an `execution` attribute and then
overwrites it with the element's node name, so `<conditions execution="parallel">`
tells a human something but does not change what runs. Use the element name.

### Configuration and inheritance

`<configuration>` blocks contribute static metadata, inherited down the tree. A
named block can be pulled in from anywhere by name:

```xml
<configuration name="common">
  <property name="FileManagerUrl" value="[FILEMGR_URL]" envReplace="true"/>
</configuration>

<configuration extends="common">
  <property name="MetFileExtension" value="cas"/>
</configuration>
```

`envReplace="true"` substitutes `[NAME]` from the environment. Naming a group in
`extends` that no file defines is a hard error at startup.

## Loading

`init()` makes three passes over each file. The order matters, because each pass
depends on the one before it.

```mermaid
flowchart TD
  A["XML files in packagedRepo.dir.path"] --> B["1 - loadConfiguration<br/>configuration blocks, extends, p: attributes"]
  B --> C["2 - loadTaskAndConditionDefinitions<br/>register standalone task and condition ids"]
  C --> D["3 - loadGraphs<br/>recursive descent, one Graph per element"]
  D --> E["expandWorkflowTasksAndConditions<br/>Graph becomes workflow, task or condition"]
  E --> F["computeEvents<br/>rewrite nesting into events"]
  F --> G["computeWorkflowConditions<br/>hoist workflow conditions into a task"]
  G --> H["workflows, tasks, conditions, eventWorkflowMap"]
```

Pass 2 exists so that pass 3 can resolve an `id-ref` to something already
registered — which is why definitions may appear after their uses, and in other
files.

`Graph` is the parse tree: one node per XML element, each with a parent and
children. `expandWorkflowTasksAndConditions` then reads each node's execution
type and produces the matching domain object, attaching it to the parent —
a condition to the enclosing workflow or task, a task to the enclosing workflow.

## What gets rewritten

The engine runs a flat workflow of tasks and enforces conditions only on tasks.
The XML says more than that, so the last two passes reshape the model. Four
rewrites, and each one is visible in what the repository returns.

```mermaid
flowchart LR
  subgraph W["What you wrote"]
    P["parallel: Outer"]
    P --> S["sequential: Inner"]
    P --> T["task: Intensive"]
    S --> T1["task: Hello"]
    S --> T2["task: Goodbye"]
  end

  subgraph R["What the engine gets"]
    E["event: Outer"]
    E --> S2["sequential: Inner<br/>Hello, Goodbye"]
    E --> D["parallel-uuid<br/>generated, wraps Intensive"]
  end

  W ==>|computeEvents| R
```

**1. Every workflow id in the file is an event.** There is no event declaration
in this dialect. `getRegisteredEvents()` returns workflow ids, and you start a
workflow by sending an event named after it.

> The generated `parallel-<uuid>` wrappers from rewrite 3 are the exception, and
> the two maps disagree about them: they appear in `getWorkflows()` but have no
> event of their own. `computeEvents()` snapshots the workflow list before it
> starts, and the wrappers are created while it runs, so no event is ever
> registered for them. The effect is reasonable — a wrapper exists only to carry
> one task inside its parent — but do not assume the two maps agree.

**2. A nested workflow becomes a redirect.** Inside a `sequential` parent, a
child workflow is replaced by a generated `BranchRedirector` task whose
`eventName` is the child's id. Reaching that task fires the event, which starts
the child. Nesting is flattened into a chain of events, not executed as a tree —
so a parent does **not** wait for a child workflow to finish.

**3. A parallel workflow does not survive as a workflow.** It is removed from
the workflow map, and its children are registered under its event instead, so
firing the event starts all of them at once. A child that is a bare task is
first wrapped in a generated single-task workflow called `parallel-<uuid>`.

> `getWorkflowById("urn:oodt:TestParallel")` returns `null`.
> `getWorkflowsForEvent("urn:oodt:TestParallel")` returns its children.
> This surprises people. It is not a bug.

**4. Workflow-level conditions are hoisted.** Conditions attached to a workflow
are moved into a generated no-op task inserted at position 0, because the engine
only enforces conditions that belong to a task.

All four happen during construction, so the model is fully expanded before any
caller sees it. The generated ids — `redirector-<uuid>`, `parallel-<uuid>`, and
the hoisted conditions task — show up in anything reporting on a running
workflow, including OPSUI. They are expected.

## Where it sits

```mermaid
flowchart TD
  X["wengine XML"] --> PWR["PackagedWorkflowRepository"]
  PWR -->|"ParentChildWorkflow + Graph"| WPQ["WorkflowProcessorQueue"]
  WPQ -->|"WorkflowProcessor tree"| TQ["TaskQuerier"]
  TQ -->|"runnable TaskProcessors"| TR["TaskRunner"]
  TR --> ER["EngineRunner"]
  ER --> LOC["AsynchronousLocalEngineRunner"]
  ER --> RES["ResourceRunner"]
  PWR -.->|"lifecycle states"| WLM["WorkflowLifecycleManager"]
```

The repository produces `ParentChildWorkflow`, a `Workflow` that also carries
its `Graph`. `WorkflowProcessorQueue` converts that into the processor tree the
queue-based engine walks. Everything downstream of that point is described in
[Workflow Management](Workflow-Management).

## Gotchas

- **A parallel workflow is not retrievable by id.** See rewrite 3.
- **A sequential parent does not wait for a nested child workflow.** The child
  is started by an event and runs independently. If you need the parent to wait,
  express the dependency with conditions.
- **Ids must be unique across every file in the directory**, since they share one
  map. A duplicate id silently replaces the earlier definition.
- **`getWorkflows()` and `getRegisteredEvents()` do not agree** on generated
  wrappers. See rewrite 1.
- **`execution` attributes are ignored.** The element name decides.
- **An unresolvable `extends` fails at startup**, not lazily.
- **Every file in the directory is parsed**, including any editor backup left
  behind. Keep the directory clean.

## Source

- [`PackagedWorkflowRepository`](https://github.com/chrismattmann/mnemosyne/blob/master/workflow/src/main/java/org/apache/oodt/cas/workflow/repository/PackagedWorkflowRepository.java)
- [`Graph`](https://github.com/chrismattmann/mnemosyne/blob/master/workflow/src/main/java/org/apache/oodt/cas/workflow/structs/Graph.java)
- Worked examples: [`hello-goodbye.xml`](https://github.com/chrismattmann/mnemosyne/blob/master/workflow/src/main/resources/examples/wengine/hello-goodbye.xml),
  [`GranuleMaps.xml`](https://github.com/chrismattmann/mnemosyne/blob/master/workflow/src/main/resources/examples/wengine/GranuleMaps.xml)

## See also

- [Workflow Management](Workflow-Management)
- [Workflow2 User Guide](Workflow2-User-Guide) — the original design document, describing the pre-Apache `gov.nasa.jpl.oodt` implementation
