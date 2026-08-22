# FAQ - Resource Manager

> Imported from the archived Apache OODT Confluence wiki: [https://cwiki.apache.org/confluence/display/OODT/FAQ+-+Resource+Manager](https://cwiki.apache.org/confluence/display/OODT/FAQ+-+Resource+Manager)
> Confluence page id: `27845572`; version: `3`; updated: `2012-05-02T11:00:14.000Z`.
> **Mnemosyne** is the continuation of Apache OODT, which the Apache Software Foundation retired to the [Attic](https://attic.apache.org/projects/oodt.html) in April 2023. *Apache OODT* is the legacy name. Technical identifiers such as `OODT_HOME`, `oodt-core` and `org.apache.oodt.*` class names are unchanged in the software and are correct as written.

This page is a collection of gotcha's and surprises I have come across while using the Resource Manager. If you encounter any of your own, please add them here including the errors from the logs, to people will be able to find this page via Google.

### Q: Whenever I submit more jobs than the number of available nodes in nodes.xml I get the following error message: **Failed to find available node for job spec : null**

**cas_resource0.log**

    INFO: Assigning job: [TestJob] to node: [cervin-7]
    May 2, 2012 7:42:56 AM org.apache.oodt.cas.resource.jobqueue.JobStack addJob
    INFO: Added Job: [2012-05-02T07:42:56.024-07:00] to queue
    May 2, 2012 7:42:56 AM org.apache.oodt.cas.resource.scheduler.LRUScheduler run
    INFO: Obtained Job: [2012-05-02T07:42:55.193-07:00] from Queue: Scheduling for execution
    May 2, 2012 7:42:56 AM org.apache.oodt.cas.resource.scheduler.LRUScheduler run
    WARNING: Error scheduling job: [2012-05-02T07:42:55.193-07:00]: Message: Failed to find available node for job spec : null

### A: This happens when you drop nodes from the nodes.xml file and you do not drop them from the node-to-queue-mapping.xml file. It is critical to keep the list of nodes in BOTH FILES synched up.
