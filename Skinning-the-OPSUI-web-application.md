# Skinning the OPSUI web application

> Imported from the archived Apache OODT Confluence wiki: [https://cwiki.apache.org/confluence/display/OODT/Skinning+the+OPSUI+web+application](https://cwiki.apache.org/confluence/display/OODT/Skinning+the+OPSUI+web+application)
> Confluence page id: `31818726`; version: `7`; updated: `2017-04-16T17:13:36.000Z`.
> **Mnemosyne** is the continuation of Apache OODT, which the Apache Software Foundation retired to the [Attic](https://attic.apache.org/projects/oodt.html) in April 2023. *Apache OODT* is the legacy name. Technical identifiers such as `OODT_HOME`, `oodt-core` and `org.apache.oodt.*` class names are unchanged in the software and are correct as written.

This document describes the steps involved in skinning the OPSUI web application and/or using the pre-existing skins.

## Using existing skins

Currently, 3 skins are provided by default within OPSUI. See below for examples. 

|  |  |
|----|----|
| Skin name | Screenshot |
| "cleanwhite" (default) | ![](https://cwiki.apache.org/confluence/download/thumbnails/31818726/Screen%20shot%202013-04-18%20at%205.39.24%20PM.png?version=1&modificationDate=1366317723000&api=v2) |
| "navyblue" | ![](https://cwiki.apache.org/confluence/download/thumbnails/31818726/Screen%20shot%202013-04-18%20at%205.40.26%20PM.png?version=1&modificationDate=1366317723000&api=v2) |
| "classic" | ![](https://cwiki.apache.org/confluence/download/thumbnails/31818726/Screen%20shot%202013-04-18%20at%205.36.59%20PM.png?version=1&modificationDate=1366317723000&api=v2) |

#### **To switch between skins:**

1.  Open up the 'context.xml' file within your deployed webapplication archive (war) file. This is usually located within opsui/META-INF/context.xml
2.  Scroll to the bottom of the file
3.  Change the value for the property "opsui.skin" to one of the values listed in the above table.
4.  Reload your web-application, or restart your servlet container. 
    1.  NOTE: if you have deployed a ".war" file within tomcat/webapps, in order to change your context.xml without having your changes overwritten, you must deploy your webapp as a pre-extracted directory within webapps. If you do not do this, than your modifications to context.xml may be ignored or overwritten each time tomcat restarts. 

## Create your own skin

Coming soon...
