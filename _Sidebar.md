## Overview documents ##
* [README](https://github.com/mwclient/mwclient/blob/master/README.rst): distributed with mwclient, contains a brief overview of mwclient's functionality, an example, and the license.
* [REFERENCE](https://github.com/mwclient/mwclient/blob/master/REFERENCE.md): distributed with mwclient, provides a brief, incomplete class reference.

## Tutorials ##

* [[Replacing a string for every page in a category|Tutorial:Replacing a string for every page in a category]]
* [[Creating a page listing all pages in a category|Tutorial:Creating a page listing all pages in a category]]

## Class reference ##

* [[Site]]
    * [[ConfiguredSite]]
* [[Page]]
    * [[Category]]
    * [[Image]]
* [[List]]
    * [[GeneratorList]]
        * [[Category]]
        * [[PageList]]
        * [[PagePropertyGenerator]]
    * [[PageProperty]]
        * [[RevisionsIterator]]
* [[Upload]]
    * [[UploadFile]]
    * [[UploadRawData]]
        * [[UploadDict]]
* [[ConfiguredPool]]
* [[SiteList]]
* [[WaitToken]]

### Errors ###

* [[MwClientError]]
    * [[MediaWikiVersionError]]
    * [[APIDisabledError]]
    * [[HTTPError]]
        * [[HTTPRedirectError]]
    * [[HTTPStatusError]]
    * [[MaximumRetriesExceeded]]
    * [[APIError]]
    * [[InsufficientPermission]]
        * [[UserBlocked]]
        * [[ProtectedPageError]]
    * [[EditError]]
        * [[ProtectedPageError]]
        * [[FileExists]]
    * [[LoginError]]
    * [[EmailError]]
        * [[NoSpecifiedEmail]]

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

## Miscellaneous ##
* [[Namespace index]]