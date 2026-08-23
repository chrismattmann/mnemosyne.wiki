# Workflow Management

> Imported from the archived Apache OODT Confluence wiki: [https://cwiki.apache.org/confluence/display/OODT/Workflow+Management](https://cwiki.apache.org/confluence/display/OODT/Workflow+Management)
> Confluence page id: `27828875`; version: `2`; updated: `2011-10-14T23:10:43.000Z`.
> **Mnemosyne** is the continuation of Apache OODT, which the Apache Software Foundation retired to the [Attic](https://attic.apache.org/projects/oodt.html) in April 2023. *Apache OODT* is the legacy name. Technical identifiers such as `OODT_HOME`, `oodt-core` and `org.apache.oodt.*` class names are unchanged in the software and are correct as written.

### Overview

We'd like to support what is normally called [Workflow](http://www.gridbus.org/reports/GridWorkflowTaxonomy.pdf) by taking the existing processing pipeline capabilities out of the existing CAS, and separating these capabilities, untying them from their relationship with file management and product ingestion. In order to support generic Workflow, there needs to be the separate notion of "Workflow Management". This page will discuss what capabilities a Workflow Manager should have.

#### Desired Capabilities

- Workflow should be represented as a graph. This will allow for true parallelism.

<!-- -->

- We should support identified [workflow patterns](http://is.tm.tue.nl/research/patterns/) especially control-flow. The current level of support for control-flow has to a large extent been relegated to tasks. A collection of tasks is associated with a product ingestion and there is only a priority to sort out the order of execution.

<!-- -->

- Data-flow should be captured. Since we are in the business of doing science processing our tasks are focused on inputs and outputs. The workflow should be able to minimally hook together input and output streams between tasks. If we take this one step further we could create record based streams to allow for horizontal parallelism. Futhermore, if we are able to capture the streams they can be perserved for traceability.

<!-- -->

- Workflow need not have any interaction with a database. What if one wants to persist a workflow in XML? Or as a flat file, or some other lightweight format?

#### See also

- [Packaged Workflow Repository](Packaged-Workflow-Repository) — the repository behind the queue-based engine, the nesting XML dialect it reads, and the four ways it rewrites a model before the engine sees it

#### Resources

- [Presentation on Workflow Management given by Chris at the OODT Component Working Group](https://cwiki.apache.org/confluence/download/attachments/27828875/Workflow%20Management.ppt?version=1&modificationDate=1318633906000&api=v2)
