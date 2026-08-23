# RADiX

RADiX is a Maven archetype that generates a full Mnemosyne stack — File Manager,
Workflow Manager, Resource Manager, Crawler, Solr, PGE, PCS, and Tomcat — as a
starting point for a new pipeline.

Archetypes live in the source tree:

- [`mvn/archetypes/radix`](https://github.com/chrismattmann/mnemosyne/tree/master/mvn/archetypes/radix)
- [`mvn/archetypes/opsui`](https://github.com/chrismattmann/mnemosyne/tree/master/mvn/archetypes/opsui)

Runtime: **JDK 21**, **Maven 3**. Coordinates:
`ai.mattmann.mnemosyne` / version `1.11.0`.

Working deployments: [DRAT](https://github.com/chrismattmann/drat) and
[BigTranslate](https://github.com/chrismattmann/bigtranslate).

The `radix-archetype` module is **not** published to Maven Central
(`maven.deploy.skip` is set). Install Mnemosyne locally first, then generate.

## Generate a project

```bash
git clone https://github.com/chrismattmann/mnemosyne.git
cd mnemosyne
mvn clean install -DskipTests -Dmaven.javadoc.skip=true
```

Then, from the directory where you want the new project:

```bash
mvn archetype:generate \
    -DarchetypeGroupId=ai.mattmann.mnemosyne \
    -DarchetypeArtifactId=radix-archetype \
    -DarchetypeVersion=1.11.0 \
    -Doodt=1.11.0 \
    -DgroupId=com.mycompany \
    -DartifactId=oodt \
    -Dversion=1.0-SNAPSHOT \
    -DinteractiveMode=false
```

| Property | Meaning |
|---|---|
| `groupId` | Your namespace |
| `artifactId` | Short project name (directory name) |
| `version` | Initial version of *your* project |
| `oodt` | Mnemosyne version to depend on — `1.11.0` |

A convenience wrapper lives at
[`mvn/archetypes/radix/src/main/resources/bin/radix`](https://github.com/chrismattmann/mnemosyne/blob/master/mvn/archetypes/radix/src/main/resources/bin/radix).
That file still has the retired `org.apache.oodt` / `1.9.1` coordinates. If you
use it, change those to `ai.mattmann.mnemosyne` / `1.11.0` first. Do **not**
curl the old `apache/oodt` trunk copy.

Do not mix `org.apache.oodt:*` and `ai.mattmann.mnemosyne:*` on one classpath.

## Build, unpack, start

```bash
mv oodt oodt-src
cd oodt-src
mvn install
mkdir ../oodt
tar -xvf distribution/target/oodt-distribution-*-bin.tar.gz -C ../oodt
cd ../oodt
export JAVA_HOME=/path/to/jdk-21   # must be 21, not Java 6/8
./bin/oodt start
./resmgr/bin/batch_stub 2001
```

OPSUI: <http://localhost:8080/opsui>

Default ports after `./bin/oodt start`:

| Process | Port |
|---|---|
| File Manager | `9000` |
| Workflow Manager | `9001` |
| Resource Manager | `9002` |
| batch stub | `2001` |
| Crawler | `9020` |
| OPSUI (Tomcat) | `8080` |

A running manager at `http://localhost:9000/` (and `9001`, `9002`) answers
`Method GET not implemented (try POST)`. That means the process is up.

`./bin/oodt start` returns quickly. That is normal. Confirm in OPSUI, or:

```bash
./bin/oodt start|stop|restart
./bin/oodt start|stop|restart filemanager   # or workflowmanager, crawler
```

Solr catalog instead of Lucene:

```bash
mvn clean package -Pfm-solr-catalog
```

## If it does not start

`JAVA_HOME` must point at **JDK 21**. The common failure is a leftover Java 6/8
home in `~/.bashrc`. Logs: `$OODT_HOME/tomcat/logs` and `$OODT_HOME/logs/oodt.out`.

If start/stop says a manager is still running:

1. `./bin/oodt stop`
2. Remove leftover `*.pid` files from the manager `run/` directories
   (for example `cas.filemgr.pid`)
3. `./bin/oodt start`

## Layout

After unpack:

```
$OODT_HOME
  bin/            start/stop/restart
  crawler/        policy, scripts
  data/           archive, catalog, failure, met, staging, work, workflow
  extensions/     your extractors, versioners, tasks, actions
  filemgr/
  logs/
  pcs/
  pge/
  resmgr/
  tomcat/         OPSUI and related webapps
  workflow/
```

| Path | What |
|---|---|
| `data/archive` | File Manager product store |
| `data/staging` | Crawler watches this |
| `data/catalog` | Lucene index, if you use that catalog |
| `data/failure` | Failed ingestions |
| `extensions` | Project-specific plugins |

Generated source (before `mvn install`) keeps per-component `policy/`, `bin/`,
and `etc/` next to `distribution/`, `webapps/`, and `extensions/`. Put that
tree in git; the unpacked `$OODT_HOME` is a build output.

The generated project also includes `docker-compose.yml` and `kubernetes/`.
RADiX compose ports differ from [`deployment/docker-compose.yml`](Docker-powered-OODT)
(Resource Manager `9001`, Workflow Manager `9002`). See [Docker](Docker-powered-OODT).

## See also

- [Getting Started](Getting-Started)
- [Building Mnemosyne](Building-OODT)
- [Docker](Docker-powered-OODT)
- [Solr with RADiX](Integrating-Solr-with-OODT-RADiX)
- [Maven Archetypes](Maven-Archetypes-for-OODT)

Vagrant-based RADiX installs are under [Old](Old/Vagrant-Powered-OODT).
