# Mnemosyne

**Mnemosyne** is data pipeline and catalog middleware: it ingests data, runs it
through processing stages, and remembers everything about every product it
produces — where it came from, what generated it, and what it became.

It is the continuation of **Apache OODT**, created at NASA's Jet Propulsion
Laboratory and, in 2010, the first NASA project ever contributed to the Apache
Software Foundation. The ASF
[retired it to the Attic in April 2023](https://attic.apache.org/projects/oodt.html)
because the community had wound down, not because the software stopped working.

Mnemosyne is named for the Titaness of memory, mother of the Muses. What this
software actually provides is an unbroken record: every data product, its
lineage, and the configuration that produced it. Provenance is the product.

```xml
<dependency>
  <groupId>ai.mattmann.mnemosyne</groupId>
  <artifactId>cas-filemgr</artifactId>
  <version>1.11.0</version>
</dependency>
```

Source and issues: <https://github.com/chrismattmann/mnemosyne>

> **Note on naming.** *Apache OODT* is the legacy name; these pages were
> imported from its Confluence wiki. Technical identifiers were deliberately
> left alone, so `OODT_HOME`, `oodt-core`, the `./bin/oodt` launcher and
> `org.apache.oodt.*` class names are unchanged in the software and are correct
> as written throughout this wiki.

---

> Imported from the archived Apache OODT Confluence wiki: [https://cwiki.apache.org/confluence/display/OODT/Apache+OODT](https://cwiki.apache.org/confluence/display/OODT/Apache+OODT)
> Confluence page id: `13271361`; version: `96`; updated: `2019-03-26T21:53:48.000Z`.
> **Mnemosyne** is the continuation of Apache OODT, which the Apache Software Foundation retired to the [Attic](https://attic.apache.org/projects/oodt.html) in April 2023. *Apache OODT* is the legacy name. Technical identifiers such as `OODT_HOME`, `oodt-core` and `org.apache.oodt.*` class names are unchanged in the software and are correct as written.

![](https://cwiki.apache.org/confluence/download/attachments/13271361/pvee.oodt.png?version=1&modificationDate=1290520812000&api=v2)

**Grid Middleware Framework for Science Data Processing, Information Integration and Retrieval**



Apache Object Oriented Data Technology (OODT) is the smart way to integrate and archive your processes, your data, and its metadata. OODT allows you to:

- Generate Data
- Process Data
- Manage Your Data
- Distribute Your Data
- Analyze Your Data Allowing for the integration of data, computation, visualization and other components.

OODT also allows for remote execution of jobs on scalable computational infrastructures so that computational and data- intensive processing can be integrated into OODT’s data processing pipelines using cloud computing and high-performance computing environments.



![Components of OODT](https://cwiki.apache.org/confluence/download/attachments/13271361/687474703a2f2f6f6f64742e6170616368652e6f72672f696d672f6f6f64742d646961672e706e67.png?version=1&modificationDate=1553185688000&api=v2 "Components of OODT")

*Components of OODT*

**OODT is Middleware for Metadata**

- Transparent access to distributed resources
- Data discovery and query optimization
- Distributed processing and virtual archives

**OODT is a Software Architecture**

- Models for information representation
- Solutions to knowledge capture problems
- Unification of technology, data, and metadata

# Why Mnemosyne?

Traditional processing pipelines are commonly made up of custom UNIX shell scripts and fragile custom written glue code. Mnemosyne uses structured XML-based capturing of the processing pipeline that can be understood and modified by non-programmers to create, edit, manage and provision workflow and task execution.

OODT is used on a number of successful projects at [NASA's Jet Propulsion Laboratory/California Institute of Technology](http://jpl.nasa.gov/), and many other research institutions and universities, specifically those part of the:

- [National Cancer Institute's (NCI's) Early Detection Research Network (EDRN)](http://cancer.gov/edrn) project - over 40+ institutions all performing research into discovering biomarkers which are early indicators of disease.
- [NASA's Planetary Data System (PDS)](http://pds.nasa.gov/) - NASA's planetary data archive, a repository and registry for all planetary data collected over the past 30+ years.
- various Earth Science data processing missions, including [Seawinds/QuickSCAT](http://seawinds.jpl.nasa.gov/), the [Orbiting Carbon Observatory](http://oco.jpl.nasa.gov/), the [NPP Sounder PEATE project](http://jointmission.gsfc.nasa.gov/), and the [Soil Moisture Active Passive (SMAP)](http://smap.jpl.nasa.gov/) mission.
- [Apache DRAT](https://github.com/apache/drat)- A distributed release audit tool written on top of OODT's capabilities.

OODT is a Top Level project of the Apache Software Foundation<http://www.apache.org/>.

# Getting Started

OODT is a middleware, hence it is not an out-of-the-box solution. However, we created the RADiX build system to make it easy to get started with OODT. RADiX manages all the hard work behind-the-scenes, and compiles a fully-operational OODT platform that is ready for development and deployment. We use RADiX to provide pre-configured build environments using Vagrant and Docker.

## Option 1 - Using Vagrant

This user-guide will help you understand, and set up a Vagrant powered Virtual Machine containing a pre-configured OODT installation.

Link - [Vagrant Powered OODT](Vagrant-Powered-OODT)

## Option 2 - Using Docker

Link - [Docker powered OODT](Docker-powered-OODT)

## Option 3 - Using RADiX

You can also ignore Vagrant and Docker altogether and build OODT using RADiX on your local machine. Check out [this video](https://youtu.be/ZYlFqXVUlyw) to see the RADiX build system in action.

Link - [RADiX Powered By OODT](RADiX-Powered-By-OODT)

## Option 4 - Build Straight From Source

Link - [Building OODT](Building-OODT)

# Key Components


**OODT Components**

<table>
<tbody>
<tr>
<th><p>Project Home</p></th>
<th><p>User Docs</p></th>
<th><p>Dev Docs</p></th>
<th><p>Tutorials</p></th>
<th><p>Tracker</p></th>
</tr>
&#10;<tr>
<td><p><a href="OODT-Core">Core</a></p></td>
<td><p><a href="Core-User-Guides">User</a></p></td>
<td><p><a href="Core-Developer-Guides">Dev</a></p></td>
<td><p><a href="Core-Tutorials">Tutorials</a></p></td>
<td><p><a href="https://github.com/chrismattmann/mnemosyne/issues">Jira</a></p></td>
</tr>
<tr>
<td><p><a href="Catalog-and-Archive">Catalog and Archive</a></p></td>
<td><p><a href="CAS-User-Guides">User</a></p></td>
<td><p><a href="CAS-Developer-Guides">Dev</a></p></td>
<td><p><a href="CAS-Tutorials">Tutorials</a></p></td>
<td><p><a href="https://github.com/chrismattmann/mnemosyne/issues">Jira</a></p></td>
</tr>
<tr>
<td><p><a href="OODT-Grid">Grid</a></p></td>
<td><p><a href="Grid-User-Guides">User</a></p></td>
<td><p><a href="Grid-Developer-Guides">Dev</a></p></td>
<td><p><br />
</p></td>
<td><p><a href="https://github.com/chrismattmann/mnemosyne/issues">Jira</a></p></td>
</tr>
</tbody>
</table>

# Contributing

- [Getting started with Mnemosyne](Getting-started-with-Apache-OODT)
- Issues and pull requests: <https://github.com/chrismattmann/mnemosyne>

The Apache JIRA, the `dev@oodt.apache.org` mailing list and the Confluence
wiki were retired with the Apache project and are no longer monitored.
