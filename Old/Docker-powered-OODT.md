# Docker

Compose for a local Mnemosyne stack lives in the source tree at
[`deployment/docker-compose.yml`](https://github.com/chrismattmann/mnemosyne/blob/master/deployment/docker-compose.yml).
That file is the source of truth for service names, ports, and volumes — not a
third-party image on Docker Hub.

Runtime: **JDK 21**, **Maven 3**, **Docker**. Coordinates:
`ai.mattmann.mnemosyne` / version `1.11.0`.

Do **not** `docker pull buggtb/oodt`. That image is not this project.

## Services

| Service | Image | Host ports | Role |
|---|---|---|---|
| `filemgr` | `oodt/filemgr:latest` | `9000`, `5005` (debug) | File Manager |
| `workflowmgr` | `oodt/workflowmgr:latest` | `9001` | Workflow Manager |
| `opsui` | `oodt/opsui:latest` | `5000` | React OPSUI |
| `tomcat` | `oodt/tomcat:latest` | `8080` | Product / workflow webapps |

Image names still use the `oodt/` prefix. That is leftover from Apache OODT and
is intentional in this tree.

Volumes bind policy and archive data from the compose directory:

- `./filemgr/data` → `/filemgr/data`
- `./filemgr/policy` → `/filemgr/policy`
- `./workflowmgr/policy` → `/workflowmgr/policy`

`filemgr` and `workflowmgr` set `SOLR_URL=http://solr:8983`. This compose file
does not start Solr. Add a Solr service, or ignore that variable if you are
using the Lucene catalog.

Tomcat is wired to the other services:

- `FILEMGR_URL=http://filemgr:9000`
- `WORKFLOW_URL=http://workflowmgr:9001`

## Build the images

From a clone of [mnemosyne](https://github.com/chrismattmann/mnemosyne):

```bash
git clone https://github.com/chrismattmann/mnemosyne.git
cd mnemosyne
mvn clean install -Pdocker
```

The `docker` Maven profile tags images as `oodt/filemgr:latest`,
`oodt/workflowmgr:latest`, `oodt/opsui:latest`, and `oodt/tomcat:latest`. You
need Docker running for that profile.

The Dockerfiles under `filemgr/`, `workflow/`, and `webapp/tomcat/` still
`ADD` `1.10-SNAPSHOT` tarballs on a Java 8 base. Align those `ADD` lines with
the `1.11.0` artifacts you just built, and prefer a JDK 21 base, before you
rely on this stack for real work.

## Run

```bash
cd deployment
docker compose up
```

Then:

- File Manager: `http://localhost:9000/` — a running manager answers
  `Method GET not implemented (try POST)`
- Workflow Manager: `http://localhost:9001/`
- OPSUI: `http://localhost:5000/`
- Tomcat: `http://localhost:8080/`

Stop with `Ctrl-C` in the compose terminal, or `docker compose down`.

## RADiX compose

A [RADiX](RADiX-Powered-By-OODT) project ships its own `docker-compose.yml`
with crawler, File Manager, Resource Manager, Solr, Workflow Manager, and
OPSUI. Ports on that file are **not** the same as `deployment/docker-compose.yml`
(Resource Manager is `9001`, Workflow Manager is `9002`, OPSUI is `8080`). Use
one compose file or the other; do not mix the port maps.

## See also

- [Getting Started](Getting-Started)
- [RADiX](RADiX-Powered-By-OODT)
- [Building Mnemosyne](Building-OODT)

Vagrant-based installs are under [Old](Old/Vagrant-Powered-OODT).
