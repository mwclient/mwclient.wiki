**MwClientError** is the superclass (or ancestor) of all errors raised directly by mwclient, enabling you to easily separate them from exceptions thrown by the Python runtime or other libraries. It has no other special functionality.

```
try:
    run_my_tool()
except MwClientError, e:
    print 'Unexpected mwclient error occurred: ' + e.__class__.__name__
    print e.args
```

Note that mwclient invokes Python runtime libraries which may in some cases raise exceptions not derived from MwClientError.

Subclasses:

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

Superclass: [RuntimeError](http://docs.python.org/2/library/exceptions.html#exceptions.RuntimeError)

----
*This page was originally imported from the old [mwclient wiki at SourceForge](https://sourceforge.net/apps/mediawiki/mwclient/). The imported version was dated from [10:43, 21 February 2012](https://sourceforge.net/apps/mediawiki/mwclient/index.php?title=MwClientError&oldid=115), and its only editor was Derrickcoetzee ([@dcoetzee](https://github.com/dcoetzee)).*