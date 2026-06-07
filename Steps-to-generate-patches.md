# Steps to generate patches

> Imported from the archived Apache OODT Confluence wiki: [https://cwiki.apache.org/confluence/display/OODT/Steps+to+generate+patches](https://cwiki.apache.org/confluence/display/OODT/Steps+to+generate+patches)
> Confluence page id: `47383272`; version: `4`; updated: `2015-10-11T19:41:30.000Z`.
# Steps to create a Pull Request

1.  Create a JIRA issue here <https://issues.apache.org/jira/browse/OODT> (e.g., OODT-xxx where xxx is the issue ID)
2.  Sign up and login to Github
3.  Fork the Apache OODT repository (<https://github.com/apache/oodt> / <https://help.github.com/articles/fork-a-repo/>)
4.  Clone your repository(eg git clone git@github.com:myuser/oodt.git)
5.  Edit files
6.  git commit -a m "OODT-xxx my fix for issue xyz"
7.  git push
8.  Then go back to github and create a pull request(<https://help.github.com/articles/using-pull-requests/>)

# Steps to create a patch file

1.  Create a JIRA issue here <https://issues.apache.org/jira/browse/OODT> (e.g., OODT-xxx where xxx is the issue ID)
2.  Check out source code (e.g., git clone <https://git-wip-us.apache.org/repos/asf/oodt.git>)
3.  Edit files (e.g., src/main/bin/url-downloader)
4.  git status (make sure it shows things have changed)
5.  git commit -a -m "OODTxxx my commit to fix xyz"
6.  git show HEAD \> OODT-xxx.yourname.yyMMdd.patch (e.g., yyMMdd is the date)
7.  Attach your patch file obtained from step \#4 to issue at step \#0 (e.g., <https://issues.apache.org/jira/browse/OODT-756>)
