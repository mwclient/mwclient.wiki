## Overview documents ##
* [README](http://mwclient.svn.sourceforge.net/viewvc/mwclient/trunk/mwclient/README.txt?view=markup): distributed with mwclient, contains a brief overview of mwclient's functionality, an example, and the license.
* [REFERENCE](http://mwclient.svn.sourceforge.net/viewvc/mwclient/trunk/mwclient/REFERENCE.txt?view=markup): distributed with mwclient, provides a brief, incomplete class reference.

## Tutorials ##

### Easy ###

* [[Tutorial:Replacing a string for every page in a category|Replacing a string for every page in a category]]
* [[Tutorial:Creating a page listing all pages in a category|Creating a page listing all pages in a category]]

## Class reference ##

*This information is current as of mwclient version 0.6.5.*

- [[Site]]
    - [[ConfiguredSite]]
- [[Page]]
    - [[Category]]
    - [[Image]]
- [[List]]
    - [[GeneratorList]]
        - [[Category]]
        - [[PageList]]
        - [[PagePropertyGenerator]]
    - [[PageProperty]]
        - [[RevisionsIterator]]
- [[Upload]]
    - [[UploadFile]]
    - [[UploadRawData]]
        - [[UploadDict]]
- [[ConfiguredPool]]
- [[SiteList]]
- [[WaitToken]]

### Errors ###

- [[MwClientError]]
    - [[MediaWikiVersionError]]
    - [[APIDisabledError]]
    - [[HTTPError]]
        - [[HTTPRedirectError]]
    - [[HTTPStatusError]]
    - [[MaximumRetriesExceeded]]
    - [[APIError]]
    - [[InsufficientPermission]]
        - [[UserBlocked]]
        - [[ProtectedPageError]]
    - [[EditError]]
        - [[ProtectedPageError]]
        - [[FileExists]]
    - [[LoginError]]
    - [[EmailError]]
        - [[NoSpecifiedEmail]]

### Internal classes ###

#### http ####

* [[Request]]
* [[CookieJar]]
* [[Cookie]]
* [[HTTPPersistentConnection]]
    * [[HTTPConnection]]
    * [[HTTPSPersistentConnection]]
* [[HTTPPool]]

#### page_nowriteapi ####

* [[OldPage]]
* [[EditPage]]

----
*This page was originally imported from the old [mwclient wiki at SourceForge](https://sourceforge.net/apps/mediawiki/mwclient/). The imported version was dated from [23:24, 17 March 2012](https://sourceforge.net/apps/mediawiki/mwclient/index.php?title=Documentation&oldid=122), and its only editor was Derrickcoetzee ([@dcoetzee](https://github.com/dcoetzee)).*