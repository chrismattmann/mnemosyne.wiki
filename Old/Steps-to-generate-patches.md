# Steps to generate patches

> Imported from the archived Apache OODT Confluence wiki: [https://cwiki.apache.org/confluence/display/OODT/Steps+to+generate+patches](https://cwiki.apache.org/confluence/display/OODT/Steps+to+generate+patches)
> Confluence page id: `47383272`; version: `4`; updated: `2015-10-11T19:41:30.000Z`.
> **Mnemosyne** is the continuation of Apache OODT, which the Apache Software Foundation retired to the [Attic](https://attic.apache.org/projects/oodt.html) in April 2023. *Apache OODT* is the legacy name. Technical identifiers such as `OODT_HOME`, `oodt-core` and `org.apache.oodt.*` class names are unchanged in the software and are correct as written.

# Steps to create a Pull Request

1.  Create a JIRA issue here <https://github.com/chrismattmann/mnemosyne/issues> (e.g., OODT-xxx where xxx is the issue ID)
2.  Sign up and login to Github
3.  Fork the Mnemosyne repository (<https://github.com/chrismattmann/mnemosyne> / <https://help.github.com/articles/fork-a-repo/>)
4.  Clone your repository(eg git clone git@github.com:myuser/oodt.git)
5.  Edit files
6.  git commit -a m "OODT-xxx my fix for issue xyz"
7.  git push
8.  Then go back to github and create a pull request(<https://help.github.com/articles/using-pull-requests/>)

# Steps to create a patch file

1.  Create a JIRA issue here <https://github.com/chrismattmann/mnemosyne/issues> (e.g., OODT-xxx where xxx is the issue ID)
2.  Check out source code (e.g., git clone <https://github.com/chrismattmann/mnemosyne)
3.  Edit files (e.g., src/main/bin/url-downloader)
4.  git status (make sure it shows things have changed)
5.  git commit -a -m "OODTxxx my commit to fix xyz"
6.  git show HEAD \> OODT-xxx.yourname.yyMMdd.patch (e.g., yyMMdd is the date)
7.  Attach your patch file obtained from step \#4 to issue at step \#0 (e.g., <https://github.com/chrismattmann/mnemosyne/issues>)
