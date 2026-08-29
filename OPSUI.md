# OPSUI

OPSUI is the operator UI for Mnemosyne. It is a Vue 3 single-page app at
`/opsui/` on the stack’s Tomcat. It talks to File Manager, Workflow Manager,
and Resource Manager through PCS services at `/pcs/services/`.

It replaced the JSP / JSF PCS OPSUI (`cleanwhite` / `navyblue` / `classic`
skins, `pcs-opsui` Maven WAR, `tomcat:run-war`). Those pages are under
[Old](Old).

Screenshots below are from a live [BigTranslate](https://github.com/chrismattmann/bigtranslate)
run: 11 employment TSVs, 52 splits, 63 workflow instances, all FINISHED.

## Open it

On a running stack:

<http://localhost:8080/opsui/>

Hash routes (no extra slash after `#`):

| View | Hash |
|---|---|
| Status | `#status` |
| Catalog | `#catalog` |
| Type | `#catalog/<typeName>` |
| Product | `#product/<name-or-id>` |
| Instances | `#instances/ALL` · `#instances/PGE%20EXEC` |
| Instance | `#instance/<id>` |
| Workflows | `#workflows` |
| Workflow | `#workflow/<id>` |
| Resources | `#resources` |

Status, catalog, type, instances, instance detail, resources, and a workflow’s
recent runs refresh every 8 seconds while you stay on the page. They show
**refreshed N ago**. A failed poll keeps the last payload and marks **stale**.

## Status

![OPSUI Status](https://raw.githubusercontent.com/wiki/chrismattmann/mnemosyne/images/opsui-status.png)

File Manager, Workflow Manager, and Resource Manager as UP/DOWN. Job counts
by state (click a state to open Instances filtered to it). Latest ingested
files. Crawlers and batch stubs are on-demand: **not running** is expected
unless a crawl or batch job is in flight.

Daemon names on the cards open that component’s configuration.

## Catalog

![OPSUI Catalog](https://raw.githubusercontent.com/wiki/chrismattmann/mnemosyne/images/opsui-catalog.png)

Product types in File Manager. Empty types are hidden by default; **Show empty
types** reveals them. Types are sortable.

Two ways in without hunting:

- **Query** — catalog SQL, e.g. `SELECT Filename FROM *`. A query returns at
  most 200 products.
- **Open** — jump to a product by name or id, no SQL.

## Type products

![OPSUI type products with Load more](https://raw.githubusercontent.com/wiki/chrismattmann/mnemosyne/images/opsui-type-more.png)

Twenty products per page. **Load more · N remaining** appends the next page
for this visit. Leave the type (Catalog, a product, another type) and the next
visit starts at page 1 again — the hash does not remember page 3.

The 8-second refresh updates counts and the pages already on screen. It does
not swallow pages you have not asked for, so the button stays until you are
done.

## Product

![OPSUI product, peek, metadata, and lineage](https://raw.githubusercontent.com/wiki/chrismattmann/mnemosyne/images/opsui-product-full.png)

References, a 2 KB peek of the bytes (download for the rest), metadata, and
lineage as from → this → into bubbles. Pedigree comes from File Manager
metadata (`InputFiles`, `Filename`, `SplitFilename`, `TsvFile`) plus Solr
postings where the pipeline wrote them.

A missing product is a quiet “not in File Manager” page, not a File Manager
DOWN banner.

## Instances

![OPSUI workflow instances](https://raw.githubusercontent.com/wiki/chrismattmann/mnemosyne/images/opsui-instances.png)

Every run Workflow Manager knows about. Columns: id, workflow, product, status,
task, started, ended, wall clock. Sort any column. Filter by status, workflow,
and calendar **On or after** (the date as shown, not the UTC day). Those two
filters live in the hash, so you can copy the URL.

`#instances/PGE%20EXEC` is the live slice of a run. Wall clock on running jobs
ticks once a second. Status filters and the table refresh in place.

Open a row for the instance graph (FINISHED vs the current task), metadata, and
**files this run produced** (JobId query — Split outputs are File Manager
products; Translate outputs often are not).

## Workflows

![OPSUI workflow definitions](https://raw.githubusercontent.com/wiki/chrismattmann/mnemosyne/images/opsui-workflows.png)

Registered workflow definitions.

![OPSUI workflow with recent instances](https://raw.githubusercontent.com/wiki/chrismattmann/mnemosyne/images/opsui-workflow.png)

A workflow page is the graph, the task list, and the **25 most recent
instances** of that workflow. Task and condition pages have Back to the
workflow you came from.

## Resources

![OPSUI resources](https://raw.githubusercontent.com/wiki/chrismattmann/mnemosyne/images/opsui-resources.png)

Resource Manager nodes, queues, and queued jobs. A node whose URL is a batch
stub is a separate on-demand daemon; **not running** is expected unless a batch
job is in flight.

## What this is not

- Not the JSP PCS OPSUI. Skins, `opsui.skin` in `context.xml`, and the
  `org.apache.oodt:pcs-opsui` Maven WAR are [Old](Old/Skinning-the-OPSUI-web-application).
- Not CAS Curator. Curator and `/curator` services are gone;
  [Old](Old/Using-CAS-Curator).
- Not a Docker image on port 5000. That compose stack is
  [Old](Old/Docker-powered-OODT).

## Run it

OPSUI ships in the `pcs-opsui` WAR (`ai.mattmann.mnemosyne`, 1.11.0, JDK 21)
and is unpacked with a [RADiX](RADiX-Powered-By-OODT) project under
`tomcat/webapps/opsui`. BigTranslate is the working example:

<https://github.com/chrismattmann/bigtranslate>

Build from source: [Building Mnemosyne](Building-OODT). The UI source is
`pcs/opsui/src/main/webapp/resources/` (Vue 3, Vite, `base: '/opsui/'`).

## Old OPSUI pages

- [Quick Start for PCS OPSUI](Old/Quick-Start-for-PCS-OPSUI) — JSP UI, 2011
  ApacheCon video, OCO “classic” theme
- [Running multiple OPSUI](Old/Running-multiple-Apache-OODT-OPSUI) — many
  Tomcat context files, one JSP WAR
- [Skinning OPSUI](Old/Skinning-the-OPSUI-web-application) — `cleanwhite` /
  `navyblue` / `classic`
