# Getting started with Mnemosyne

How to work on the code. For installing and running, see
[Getting Started](Getting-Started).

## Source

```bash
git clone https://github.com/chrismattmann/mnemosyne.git
cd mnemosyne
mvn clean install
```

JDK 21, Maven 3. Details: [Building Mnemosyne](Building-OODT).

## Issues and pull requests

Use GitHub:

<https://github.com/chrismattmann/mnemosyne/issues>

<https://github.com/chrismattmann/mnemosyne/pulls>

The Apache JIRA, `dev@oodt.apache.org` / `user@oodt.apache.org`, Subversion,
and Confluence are retired with the Apache project. Do not file there.

## What to read in the tree

| Area | Path |
|---|---|
| File Manager | `filemgr/` |
| Workflow | `workflow/` |
| Resource Manager | `resource/` |
| Crawler | `crawler/` |
| PGE | `pge/` |
| Curator | `curator/` |
| OPSUI / PCS | `pcs/` |
| CLI | `cli/` |
| RADiX archetypes | `mvn/archetypes/` |
| Docker | `deployment/` |

[Extension points](Where-and-what-are-the-extension-points) describes how
catalogs, repository managers, and similar pieces plug in.

## Docs

This wiki is the documentation. Current pages are in the sidebar. Apache
OODT-era process and removed components are under [Old](Old). If you learn
something that is not written down, add it here.
