# Using OODT 0.1-incubating dependency fixer tool

> Imported from the archived Apache OODT Confluence wiki: [https://cwiki.apache.org/confluence/display/OODT/Using+OODT+0.1-incubating+dependency+fixer+tool](https://cwiki.apache.org/confluence/display/OODT/Using+OODT+0.1-incubating+dependency+fixer+tool)
> Confluence page id: `25201366`; version: `3`; updated: `2011-02-10T13:50:07.000Z`.
> **Mnemosyne** is the continuation of Apache OODT, which the Apache Software Foundation retired to the [Attic](https://attic.apache.org/projects/oodt.html) in April 2023. *Apache OODT* is the legacy name. Technical identifiers such as `OODT_HOME`, `oodt-core` and `org.apache.oodt.*` class names are unchanged in the software and are correct as written.

# Rationale

The OODT 0.1-incubating dependency fixer tool allows for OODT 0.1-incubating components to be built and installed within a user's local maven repository. The tool seeks to address the build issue described in the following JIRA issue: <https://github.com/chrismattmann/mnemosyne/issues>

# Requirements

1.  Maven 2.2.0 +
2.  Ant 1.7.1

# Steps

1.  Obtain dependency fixer tool (not yet available.. stay tuned)

2.  By default, all OODT 0.1-incubating components are downloaded, built, and installed. A subset of OODT 0.1-incubating components can be specified by editing the following file:

         src/main/ant/fix_oodt_version.xml

3.  Run the dependency fixer tool by navigating to the root directory of the dependency fixer package, and issuing the following command:

         sudo mvn validate

4.  Monitor the progress and status of the dependency fixer build by viewing logs within

         target/svn.oodt.*.log

         target/mvn.*.log

5.  It is possible the build may fail before completing. Re-issuing the mvn validate command may fix the build error, this type of situation is possible.

6.  If the build is successful, you are done! Make sure to validate by checking the maven log files within 'target/'
