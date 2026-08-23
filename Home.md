# Mnemosyne

**Mnemosyne** is data pipeline and catalog middleware: it ingests data, runs it
through processing stages, and remembers everything about every product it
produces — where it came from, what generated it, and what it became.

It is named for the Titaness of memory, mother of the Muses. Provenance is the
product. It is the continuation of Apache OODT, created at NASA JPL and retired
to the [Apache Attic](https://attic.apache.org/projects/oodt.html) in April 2023.
Launcher names such as `OODT_HOME` and Java packages `org.apache.oodt.*` are
unchanged on purpose.

```xml
<dependency>
  <groupId>ai.mattmann.mnemosyne</groupId>
  <artifactId>cas-filemgr</artifactId>
  <version>1.11.0</version>
</dependency>
```

Source and issues: <https://github.com/chrismattmann/mnemosyne>

![Mnemosyne architecture](https://raw.githubusercontent.com/wiki/chrismattmann/mnemosyne/images/mnemosyne-architecture.png)

The **Crawler** brings products in. The **File Manager** is the system of record
— catalog, metadata, and lineage. **Workflow Manager**, **Resource Manager**, and
**PGE** process those products. **Solr** makes the catalog queryable.
**OPSUI**, **Curator**, and the **CLI** are how you operate the stack.

Pipelines are described in structured XML rather than shell glue, so they can be
read and changed by people who did not write them.

# Getting Started

Mnemosyne is middleware, not an out-of-the-box application. Start here:

1. [Getting Started](Getting-Started) — Docker, RADiX, or build from source
2. [Building Mnemosyne](Building-OODT) — JDK 21, Maven 3, `mvn clean install`
3. [Key Components](Key-Components)

Working deployments: [DRAT](https://github.com/chrismattmann/drat) and
[BigTranslate](https://github.com/chrismattmann/bigtranslate).

# Components

| Module | Role | Docs |
|---|---|---|
| **File Manager** | Catalogs products and their metadata | [Overview](CAS-File-Manager-Overview) · [User guide](OODT-Filemgr-User-Guide) · [Policy](Everything-you-want-to-know-about-File-Manager-Policy) |
| **Workflow Manager** | Orchestrates processing stages | [Packaged Workflow Repository](Packaged-Workflow-Repository) · [Help](Workflow-Manager-Help) · [Workflow2](Workflow2-User-Guide) |
| **Resource Manager** | Dispatches jobs across nodes | [FAQ](FAQ-Resource-Manager) |
| **Crawler** | Ingests products and fires post-ingest workflows | [Crawler help](OODT-Crawler-Help) |
| **PGE** | Wraps executables as pipeline stages | [Learn by example](CAS-PGE-Learn-by-Example) |
| **OPSUI / Curator / CLI** | Operate and browse the stack | [OPSUI](Quick-Start-for-PCS-OPSUI) · [Curator](Using-CAS-Curator) · [CLI](OODT-CLI) |
| **Solr catalog** | Query the File Manager | [Quick start](Solr-File-Manager-Quick-Start-Guide) |

Coming from XML-RPC-era OODT? See the [Avro RPC upgrade](OODT-XMLRPC-AvroRPC-Upgrade).

# Heritage

OODT ran real science at JPL and elsewhere before the ASF retirement:

- NASA Earth science missions (OCO, Seawinds/QuickSCAT, NPP Sounder PEATE, SMAP)
- [NASA's Planetary Data System (PDS)](http://pds.nasa.gov/)
- [NCI Early Detection Research Network (EDRN)](http://cancer.gov/edrn)
- [DRAT](https://github.com/chrismattmann/drat) and
  [BigTranslate](https://github.com/chrismattmann/bigtranslate), built on top of it

Apache OODT is the legacy name. If you searched for it, you are in the right place.

Older Confluence pages (ASF process, Push-Pull, XMLPS, Vagrant, XML-RPC, Streaming)
live under [Old](Old).

# Contributing

Issues and pull requests: <https://github.com/chrismattmann/mnemosyne>

See [Getting started with Mnemosyne](Getting-started-with-Apache-OODT). The Apache
JIRA, `dev@oodt.apache.org`, and Confluence are retired and unmonitored.
