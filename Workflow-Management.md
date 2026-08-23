# Workflow Management

The Workflow Manager orchestrates processing stages. Pipelines are XML, not
shell glue. Start here, then pick the engine and repository you actually run.

## Start here

- [Packaged Workflow Repository](Packaged-Workflow-Repository) — the repository
  behind the queue-based engine, the nesting XML dialect, and the four rewrites
  it applies before the engine sees a model
- [Workflow Manager Help](Workflow-Manager-Help) — thread pools, Resource Manager
  queue size, operational FAQ
- [Workflow2 Quick Start](Workflow2-Quick-Start-Guide)
- [Workflow2 User Guide](Workflow2-User-Guide)

## PGE

CAS-PGE wraps executables as pipeline stages. It is a separate component that
Workflow invokes.

- [Workflow and CAS-PGE](Workflow-and-CAS-PGE-world)
- [CAS-PGE Help](CAS-PGE-Help-and-Documentation)
- [CAS-PGE Learn by Example](CAS-PGE-Learn-by-Example)
- [PGE metadata precedence](Understanding-CAS-PGE-Metadata-Precendence)
- [Metadata flow during PGE processing](Understanding-the-flow-of-Metadata-during-PGE-based-Processing)

File ingest and the catalog are [File Management](File-Management), not Workflow.
