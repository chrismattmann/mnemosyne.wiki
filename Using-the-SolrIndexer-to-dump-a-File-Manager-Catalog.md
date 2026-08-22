# Using the SolrIndexer to dump a File Manager Catalog

> Imported from the archived Apache OODT Confluence wiki: [https://cwiki.apache.org/confluence/display/OODT/Using+the+SolrIndexer+to+dump+a+File+Manager+Catalog](https://cwiki.apache.org/confluence/display/OODT/Using+the+SolrIndexer+to+dump+a+File+Manager+Catalog)
> Confluence page id: `30736989`; version: `4`; updated: `2012-09-26T00:38:17.000Z`.
> **Mnemosyne** is the continuation of Apache OODT, which the Apache Software Foundation retired to the [Attic](https://attic.apache.org/projects/oodt.html) in April 2023. *Apache OODT* is the legacy name. Technical identifiers such as `OODT_HOME`, `oodt-core` and `org.apache.oodt.*` class names are unchanged in the software and are correct as written.

The SolrIndexer is a tool developed by Paul Ramirez to export a File Manager Catalog into [Apache Solr](http://lucene.apache.org/solr/).

To use the tool, from the File Manager ./bin deployment directory, run:

    java -Djava.ext.dirs=../lib org.apache.oodt.cas.filemgr.tools.SolrIndexer

This should result in:

    usage: java org.apache.oodt.cas.filemgr.tools.SolrIndexer
     -a,--all                     Index all items in catalog
     -cq,--catalogQuery <query>   Not yet implemented
     -d,--delete                  Delete items before indexing
     -fmu,--fmUrl <Filemgr URL>   URL to the CAS FileManager
     -h,--help                    Print this message
     -mf,--metFile <file>         Index this met file
     -o,--optimize                Optimize the Solr index when done
     -p,--product <productId>     Product id to index
     -su,--solrUrl <Solr URL>     URL to the Solr server

The command line arguments are fairly self descriptive. What's not is the config file that the tool takes that specifies the mapping of metadata fields from the File Manager Catalog. From [this post](http://mail-archives.apache.org/mod_mbox/oodt-user/201203.mbox/%3C89A05103-054A-48CA-A858-3AE8804D3CFB@gmail.com%3E) and the work of Tom Bennett, we see that parameter is:

    SOLR_INDEXER_CONFIG

Which takes a full file path to the indexer.properties file. You can find a sample file [here](https://github.com/chrismattmann/mnemosyne)

A sample full invocation of the tool is provided as:

    java -DSOLR_INDEXER_CONFIG=/var/kat/katconfig/static/oodt/cas-filemgr/policy/indexer.properties
    -Djava.ext.dirs=/usr/local/oodt/cas-filemgr/lib/ org.apache.oodt.cas.filemgr.tools.SolrIndexer
    --all --fmUrl http://localhost:9101
