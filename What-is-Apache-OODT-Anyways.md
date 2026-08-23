# What is Mnemosyne?

Mnemosyne ingests data, runs it through processing stages, and **remembers**
every product — origin, metadata, lineage, and the configuration that produced
it. That record is the point. Workflow and resource management are how it gets
there.

It is not a generic scheduler, and it is not a pile of shell scripts. Pipelines
are XML you can read without having written them.

## What you actually run

- **File Manager** — catalog and archive; the system of record
- **Crawler** — brings products in and can fire post-ingest workflows
- **Workflow Manager** — stages and conditions
- **Resource Manager** — where jobs run
- **PGE** — your executables, wrapped as stages
- **Solr** — optional index of the catalog
- **OPSUI / Curator / CLI** — operate it

See the diagram on [Home](Home) and the table on [Key Components](Key-Components).

## Name

Mnemosyne is the Titaness of memory. Apache OODT is the legacy name. Java
packages remain `org.apache.oodt.*`; Maven coordinates are
`ai.mattmann.mnemosyne`.
