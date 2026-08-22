# Quick Start for PCS OPSUI

> Imported from the archived Apache OODT Confluence wiki: [https://cwiki.apache.org/confluence/display/OODT/Quick+Start+for+PCS+OPSUI](https://cwiki.apache.org/confluence/display/OODT/Quick+Start+for+PCS+OPSUI)
> Confluence page id: `30749302`; version: `6`; updated: `2014-08-01T04:36:38.000Z`.
> **Mnemosyne** is the continuation of Apache OODT, which the Apache Software Foundation retired to the [Attic](https://attic.apache.org/projects/oodt.html) in April 2023. *Apache OODT* is the legacy name. Technical identifiers such as `OODT_HOME`, `oodt-core` and `org.apache.oodt.*` class names are unchanged in the software and are correct as written.

The PCS Operator Interface is a whiz bang interface for bringing together all of the CAS/PCS components (file manager, workflow manager, resource manager, crawler, etc.) under one roof, and for monitoring their status, file ingestion, job processing, etc., and then for browsing the files and metadata collected, and jobs/workflow processes being run. Provenance and pedigree are made available and tied together through the PCS trace tool which is integrated into the interface, and health and monitoring is provided by the PCS stat tool also integrated into the interface.

This is a Quick Start for getting PCS OPSUI running.

### Youtube Video from ApacheCon NA 2011

Andrew Hart took [this](https://www.youtube.com/watch?v=jqTF0M8Qk0M) Youtube video demonstrating a live deployment of PCS OPSUI. Yes, I did this live.

### Screenshots

#### OPSUI PCS Status Page

![](http://i6.minus.com/jbrDishYbIsSrj.png)

#### OPSUI Main Page

![](http://i.minus.com/j3csUiMzAtHDi.png)

#### OPSUI "Classic" Theme from the Orbiting Carbon Observatory

![](https://cwiki.apache.org/confluence/download/thumbnails/30749302/image2014-7-31%2021%3A36%3A11.png?version=1&modificationDate=1406867771000&api=v2)

------------------------------------------------------------------------

### Steps

#### Building from src

1.  Make sure all of the environment variables referenced here: <https://github.com/chrismattmann/mnemosyne are defined in your environment.
2.  Type mvn install tomcat:run-war (this will run a local instance of tomcat on port 8080 with the built WAR webapp file for the opsui).
3.  Visit <http://localhost:8080/pcs-opsui/>

#### Using the WAR directly from the central repository

1.  Grab WAR from <http://repo1.maven.org/maven2/org/apache/oodt/pcs-opsui/>
2.  Install Tomcat, or have a Tomcat server running
3.  mkdir /usr/local/opsui
4.  copy the WAR file into /usr/locall/opsui
5.  copy <https://github.com/chrismattmann/mnemosyne into /usr/local/opsui, and rename the file to pcs-opsui.xml
6.  Edit pcs-opsui.xml and make sure that the \<Context docBase="/usr/local/opsui/pcs-opsui-0.5.war"\> is set
7.  Make sure Tomcat isn't running
8.  Sym link pcs-opsui.xml to \$TOMCAT_HOME/conf/Catalina/localhost/pcs-opsui.xml
9.  Turn on Tomcat
10. Visit [http://localhost:](http://localhost)\<TOMCAT_PORT\>/pcs-opsui/
