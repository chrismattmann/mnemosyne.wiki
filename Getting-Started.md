# Getting Started

Mnemosyne is middleware: you wire File Manager, Workflow, Resource Manager,
Crawler, and PGE into a pipeline. Two ways in.

Runtime: **JDK 21**, **Maven 3**. Coordinates:
`ai.mattmann.mnemosyne` / version `1.11.0`.

## 1. RADiX

RADiX generates a full stack — File Manager, Workflow Manager, Resource Manager,
Crawler, Solr, Tomcat, OPSUI — as a starting point for a new pipeline.
Archetypes are in `mvn/archetypes/`.

[RADiX Powered By OODT](RADiX-Powered-By-OODT)

[DRAT](https://github.com/chrismattmann/drat) and
[BigTranslate](https://github.com/chrismattmann/bigtranslate) are RADiX
deployments you can read as examples.

## 2. Build from source

```bash
git clone https://github.com/chrismattmann/mnemosyne.git
cd mnemosyne
mvn clean install
```

Details: [Building Mnemosyne](Building-OODT).

Vagrant and Docker installs are preserved under [Old](Old).
