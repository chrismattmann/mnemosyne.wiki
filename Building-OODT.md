# Building Mnemosyne

Check out, build, and run a File Manager. For the rest of the stack, use
[RADiX](RADiX-Powered-By-OODT) or the [Getting Started](Getting-Started) paths.

## Prerequisites

- **JDK 21**
- **Maven 3**
- Git

```bash
java -version    # 21
mvn -version     # 3.x
```

## Clone and build

```bash
git clone https://github.com/chrismattmann/mnemosyne.git
cd mnemosyne
mvn clean install
```

Faster local install:

```bash
mvn clean install -DskipTests -Dmaven.javadoc.skip=true
```

Artifacts install to your local Maven repo under
`ai.mattmann.mnemosyne`. They are also on Maven Central as `1.11.0`.

Do **not** mix `org.apache.oodt:*` and `ai.mattmann.mnemosyne:*` on one
classpath. Packages are still `org.apache.oodt.*`; Maven will not collapse the
two groupIds. See the [project README](https://github.com/chrismattmann/mnemosyne).

## File Manager from the tarball

After the build:

```bash
mkdir -p /usr/local/mnemosyne
tar xzvf filemgr/target/cas-filemgr-*-dist.tar.gz -C /usr/local/mnemosyne
cd /usr/local/mnemosyne
ln -s cas-filemgr-* cas-filemgr
export FILEMGR_HOME=/usr/local/mnemosyne/cas-filemgr
```

Layout:

| Path | What |
|---|---|
| `bin/` | `filemgr` server and `filemgr-client` |
| `etc/` | `filemgr.properties`, `logging.properties` |
| `logs/` | log files |
| `lib/` | jars |
| `policy/` | default XML element and product-type policy |

Launchers still use names like `OODT_HOME` in some scripts. That is intentional.

## Configure (XML policy + Lucene catalog)

Edit `$FILEMGR_HOME/bin/filemgr`:

- `SERVER_PORT` — default `9000`
- `JAVA_HOME` — JDK 21
- `RUN_HOME` — where the PID file is written (often `/var/run`)

Point `filemgr-client` at the same `JAVA_HOME`.

In `$FILEMGR_HOME/etc/filemgr.properties`:

- `org.apache.oodt.cas.filemgr.catalog.lucene.idxPath` — e.g.
  `$FILEMGR_HOME/catalog`. Do **not** create that directory first; File Manager
  creates it.
- `org.apache.oodt.cas.filemgr.repositorymgr.dirs` and
  `org.apache.oodt.cas.filemgr.validation.dirs` — `file://` URLs. Defaults live
  under `$FILEMGR_HOME/policy`.

RPC is **Avro**, not XML-RPC. If you are coming from a 1.9-era XML-RPC install,
read [OODT XMLRPC → AvroRPC Upgrade](OODT-XMLRPC-AvroRPC-Upgrade).

## Start and ingest a test product

```bash
cd $FILEMGR_HOME/bin
./filemgr start
```

Create `blah.txt` and an empty metadata file `blah.txt.met`:

```xml
<cas:metadata xmlns:cas="http://oodt.apache.org/1.0/cas">
</cas:metadata>
```

```bash
./filemgr-client --url http://localhost:9000 --operation \
  --ingestProduct --productName blah.txt --productStructure Flat \
  --productTypeName GenericFile \
  --metadataFile file://$FILEMGR_HOME/bin/blah.txt.met \
  --refs file://$FILEMGR_HOME/bin/blah.txt
```

A successful ingest prints an id, for example:

```
ingestProduct: Result: 3a812d86-148d-11db-a25a-f388f524a371
```

Next: [Filemgr User Guide](OODT-Filemgr-User-Guide) and
[File Manager Policy](Everything-you-want-to-know-about-File-Manager-Policy).
