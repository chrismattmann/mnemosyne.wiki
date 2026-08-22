# OODT XMLRPC --> AvroRPC Upgrade

> Imported from the archived Apache OODT Confluence wiki: [https://cwiki.apache.org/confluence/display/OODT/OODT+XMLRPC+--%3E+AvroRPC+Upgrade](https://cwiki.apache.org/confluence/display/OODT/OODT+XMLRPC+--%3E+AvroRPC+Upgrade)
> Confluence page id: `65873841`; version: `5`; updated: `2018-12-01T04:38:58.000Z`.
> **Mnemosyne** is the continuation of Apache OODT, which the Apache Software Foundation retired to the [Attic](https://attic.apache.org/projects/oodt.html) in April 2023. *Apache OODT* is the legacy name. Technical identifiers such as `OODT_HOME`, `oodt-core` and `org.apache.oodt.*` class names are unchanged in the software and are correct as written.

|  |  |
|----|----|
| Target release | 2.0 |
| Epic | <https://github.com/chrismattmann/mnemosyne/issues> |
| Document status | DRAFT |
| Document owner | [Lewis John McGibbney](https://cwiki.apache.org/confluence/display/~lewisjohnmcgibbney) |
| Designer | [Lewis John McGibbney](https://cwiki.apache.org/confluence/display/~lewisjohnmcgibbney) [Radu Manole](https://cwiki.apache.org/confluence/display/~manole.v.radu) |
| Developers | [Lewis John McGibbney](https://cwiki.apache.org/confluence/display/~lewisjohnmcgibbney) [Radu Manole](https://cwiki.apache.org/confluence/display/~manole.v.radu) [Tom Barber](https://cwiki.apache.org/confluence/display/~bugg_tb) |
| QA | [Lewis John McGibbney](https://cwiki.apache.org/confluence/display/~lewisjohnmcgibbney) [Radu Manole](https://cwiki.apache.org/confluence/display/~manole.v.radu) [Tom Barber](https://cwiki.apache.org/confluence/display/~bugg_tb) |

## Goals

- - This page describes an upgrade strategy from OODT deployments which exist using the legacy XMLRPC implementation for enabling cross-platform distributed computing tasks to the new AvroRPC implementation packaged into OODT 1.9-SNAPSHOT and above.
  - This page exists for [OODT users](http://www.mail-archive.com/GitHub Issues/msg07014.html) who may currently be using OODT XMLRPC implementations such as XmlRpcFileManager, XmlRpcFileManagerClient, XmlRpcResourceManager, XmlRpcResourceManagerClient, XmlRpcBatchStub, XmlRpcWorkflowManager, XmlRpcWorkflowManagerClient, and need to transition such implementations to the AvroRPC architecture.
  - **The overarching goal of this upgrade guide is to make this easy... we are working on it!**

## Background and strategic fit

**XML-RPC** is a [remote procedure call](https://en.wikipedia.org/wiki/Remote_procedure_call) (RPC) [protocol](https://en.wikipedia.org/wiki/Communications_protocol) which uses [XML](https://en.wikipedia.org/wiki/XML) to encode its calls and [HTTP](https://en.wikipedia.org/wiki/HTTP) as a transport mechanism. The XML-RPC protocol was originally created in 1998 and over the years, as new functionality was introduced, the standard evolved into what became [SOAP](https://en.wikipedia.org/wiki/SOAP_(protocol)).

Recent critics (from 2010 and onwards) of XML-RPC argue that RPC calls can be made with plain XML, and that XML-RPC does not add any value over XML. Both XML-RPC and XML require an application-level data model, such as which field names are defined in the XML schema or the parameter names in XML-RPC. Furthermore, XML-RPC uses about 4 times the number of bytes compared to plain XML to encode the same objects, which is itself verbose compared to [JSON](https://en.wikipedia.org/wiki/JSON).

With this in mind, we implemented a new, improved RPC implementation within OODT which leverages Apache Avro's RPC capability.

Avro; a data serialization framework, provides:

- Rich data structures.
- A compact, fast, binary data format.
- A container file, to store persistent data.
- **Remote procedure call (RPC).**
- Simple integration with dynamic languages. Code generation is not required to read or write data files nor to use or implement RPC protocols. Code generation as an optional optimization, only worth implementing for statically typed languages.

## Assumptions

- Readers are familiar with OODT data system configuration e.g. accessing filemgr.properties, workflow.properties, resource.properties, etc.
- We encourage users to comment on the wiki with improvements or over on <GitHub Issues.> The aim is for this document to enable smooth transition for our users as we upgrade OODT's RPC performance.

## User interaction and design

## Configuration Architecture e.g. How to Upgrade

The content below guides users through the actual steps required to upgrade OODT's core systems from XMLRPC → AvroRPC

### File Manager



### Workflow Manager

### Resource Manager

## Questions

Below is a list of questions to be addressed as a result of this requirements document:

|          |         |
|----------|---------|
| Question | Outcome |
|          |         |

## Not Doing

-
