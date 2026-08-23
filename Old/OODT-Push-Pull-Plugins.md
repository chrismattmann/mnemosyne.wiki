# OODT Push Pull Plugins

> Imported from the archived Apache OODT Confluence wiki: [https://cwiki.apache.org/confluence/display/OODT/OODT+Push+Pull+Plugins](https://cwiki.apache.org/confluence/display/OODT/OODT+Push+Pull+Plugins)
> Confluence page id: `27834569`; version: `10`; updated: `2018-03-08T18:25:45.000Z`.
> **Mnemosyne** is the continuation of Apache OODT, which the Apache Software Foundation retired to the [Attic](https://attic.apache.org/projects/oodt.html) in April 2023. *Apache OODT* is the legacy name. Technical identifiers such as `OODT_HOME`, `oodt-core` and `org.apache.oodt.*` class names are unchanged in the software and are correct as written.

Pushpull is deprecated... see [OODT-837](https://github.com/chrismattmann/mnemosyne/issues) - Getting issue details... STATUS

 

# CAS PushPull Plugins

Chris Mattmann has created a project at [G](http://apache-extras.org)[ithub](http://github.com/) [called](http://apache-extras.org) [oodt-pushpull-plugins](https://github.com/chrismattmann/oodt-pushpull-plugins) [to house some non Apache released Push Pull protocol plugins that contain runtime and compile-time dependencies on LGPL licensed plugins. **This is not officially Apache sanctioned code and users should leverage it at their own risk**.](http://apache-extras.org)

## Protocol Plugins

Currently the project hosts 2 plugins that implement the [org.apache.oodt.cas.pushpull.protocol.Protocol](http://oodt.apache.org/components/maven/apidocs/org/apache/oodt/cas/pushpull/protocol/Protocol.html) interface for [FTP](http://en.wikipedia.org/wiki/File_Transfer_Protocol). The plugins leverage the [Ftp4Che](http://sourceforge.net/projects/ftp4che/) and [JvFtp](http://jvftp.sourceforge.net/) LGPL licensed libraries to connect to remote sites.

## Building and Installing the plugin Jars

Follow the steps below to install the oodt-pushpull-plugins Jar file.

1.  git clone https://github.com/chrismattmann/oodt-pushpull-plugins.git

2.  cd oodt-pushpull-plugins

3.  mvn install

Then you'll have a Jar file called oodt-pushpull-plugins-core-0.6-SNAPSHOT.jar.
You can use it 2 ways:

1.  drop that Jar file into \$PUSHPULL_HOME/lib, and then reference the new ftp plugins (Ftp4CheFtpClientFactory and JvFtpClientFactory) in the PushPull ProtocolFactoryInfo.xml file (which is in the \$PUSHPULL_HOME/policy directory). 
    Notes: (1) Please also comment out the old ftp plugins (CogJGlobusFtpProtocolFactory and CommonsNetFtpProtocolFactory) in the PushPull ProtocolFactoryInfo.xml file, so that the PushPull will use the new ftp plugins instead of the old ones.

    ##### \[PUSHPULL_HOME\]/policy/ProtocolFactoryInfo.xml

        <protocol type="ftp">
            <!-- <protocolFactory class="org.apache.oodt.cas.protocol.ftp.CogJGlobusFtpProtocolFactory"/> -->
            <!-- <protocolFactory class="org.apache.oodt.cas.protocol.ftp.CommonsNetFtpProtocolFactory"/> -->
            <protocolFactory class="org.apacheextras.oodt.cas.pushpull.protocol.ftp.Ftp4CheFtpClientFactory"/>
            <protocolFactory class="org.apacheextras.oodt.cas.pushpull.protocol.ftp.JvFtpClientFactory"/>
        </protocol>

    \(2\) Please also download the [Ftp4Che](http://sourceforge.net/projects/ftp4che/) and [JvFtp](http://jvftp.sourceforge.net/) LGPL licensed libraries, and drop all the jar files into \$PUSHPULL_HOME/lib directory, so that the new ftp plugins (Ftp4CheFtpClientFactory and JvFtpClientFactory) could leverage these two libraries.

2.  use it in your Maven2 project by adding a dependency on:

        <dependency>
           <groupId>org.apacheextras.oodt</groupId>
           <artifactId>oodt-pushpull-plugins-core</artifactId>
           <version>0.6-SNAPSHOT</version>
         </dependency>
