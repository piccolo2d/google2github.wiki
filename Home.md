
On August 24th I (@mro) will

- make http://piccolo2d.googlecode.com/ show a prominent link to http://piccolo2d.mro.name/community.html
- transfer (**without any further tweaking**)
  - https://github.com/mro/piccolo2d.java to https://github.com/piccolo2d/piccolo2d.java
  - https://github.com/mro/piccolo2d.site to https://github.com/piccolo2d/piccolo2d.github.io
  - https://github.com/mro/piccolo2d.net to https://github.com/piccolo2d/piccolo2d.net
  - https://github.com/mro/pocketpiccolo2d.net to https://github.com/piccolo2d/pocketpiccolo2d.net
- edit http://piccolo2d.mro.name/community.html to match the new situation
- make piccolo2d.mro.name a https://help.github.com/articles/about-custom-domains-for-github-pages-sites/

-----------------
-----------------
-----------------

http://google-opensource.blogspot.de/2015/03/farewell-to-google-code.html
https://code.google.com/p/support-tools/wiki/MigratingToGitHub

# Todos

- Authors
- Source code (piccolo2d.java only)
- Issue tracker content
- Website history?

## Authors

based on `$ svn log --xml http://piccolo2d.googlecode.com/svn/ | grep author | sort -u | perl -pe 's/.*>(.*?)<.*/$1 = /'`

    aclamage = **aclamage@cs.umd.edu**
    allain.lalonde = @allain
    allain.lalonde@gmail.com = @allain
    atdixon = @atdixon
    atdixon@gmail.com = @atdixon
    bederson = @bederson
    cmalley@pixelzoom.com = @pixelzoom
    heuermh = @heuermh
    heuermh@gmail.com = @heuermh
    jesse = @jessegrosjean
    mr0738@mro.name = @mro
    mrohrmoser@gmx.de =  @mro
    mr.rohrmoser =  @mro
    reids@colorado.edu = @samreid
    sjc@browsecode.org = @steveonjava
    sv-reid = @samreid
    willismorse@gmail.com = **willism@shiftclick.com**

## piccolo2d.java

https://github.com/mro/piccolo2d.java via http://import.github.com/new 

------

http://git-scm.com/book/en/v1/Git-and-Other-Systems-Migrating-to-Git#Subversion  
https://code.google.com/p/support-tools/wiki/GitHubExporterFAQ
https://help.github.com/articles/importing-from-subversion/

    $ git svn clone http://piccolo2d.googlecode.com/svn/piccolo2d.java/ --authors-file=authors.txt --no-metadata -s piccolo2d.java

## Issue tracker content

https://code.google.com/p/support-tools/wiki/IssueExporterTool
...