A **Site** object represents a MediaWiki site with a particular hostname, such as the English Wikipedia with hostname en.wikipedia.org. Typical initialization of a Site:

```python
site = mwclient.Site('en.wikipedia.org')
```

Do not include the leading `http://`. By default Site assumes that `api.php` is located at path `/w/` (e.g. http://en.wikipedia.org/w/api.php). If the site you are connecting to places it in a different location, you must specify this (path must end in a `/`):

```python
site = mwclient.Site('conservapedia.com', path='/')
site = mwclient.Site('sourceforge.net', path='/apps/mediawiki/mwclient/')
```

Typically `api.php` is in the same location as `index.php`. If you edit or view source of a page, you should see the path of `index.php` in the URL (e.g. http://en.wikipedia.org/w/index.php?title=Apple&action=edit).

By default, mwclient will allow you to view but not edit pages unless you are logged in. It is good practice to always log in to an account when editing using a bot, so that it can be blocked if it malfunctions:

```python
site.login('username', 'password')
```

This will raise [[LoginError]] upon failure.

Site provides access to any page by name as a [[Page]] object via the `Pages` object:

```python
 page = site.Pages['Apple']
 template = site.Pages['Template:Stub']
 wppage = site.Pages['Wikipedia:Five pillars']
 mwpage = site.Pages['MediaWiki:Aboutsite']
 image = site.Pages['Image:Wiki.png']  # This will return an [[Image]] object
 category = site.Pages['Category:People']  # This will return a [[Category]] object
```

For images or categories, you can alternatively use the `Images` or `Categories` object and omit the namespace prefix:

```python
 image2 = site.Images['Wiki.png'] # The same image as above
 category2 = site.Categories['People'] # The same category as above
```

Currently only HTTP is supported. mwclient cannot connect by HTTPS, and cannot connect to HTTPS-only sites at all.

## Method reference ##

* *(constructor)* [[Site.__init__|__init__]]
* [[Site.login|login]]
* [[Site.allpages|allpages]]
* [[Site.alllinks|alllinks]]
* [[Site.allcategories|allcategories]]
* [[Site.allusers|allusers]]
* [[Site.blocks|blocks]]
* [[Site.deletedrevisions|deletedrevisions]]
* [[Site.email|email]]
* [[Site.expandtemplates|expandtemplates]]
* [[Site.exturlusage|exturlusage]]
* [[Site.logevents|logevents]]
* [[Site.parse|parse]]
* [[Site.random|random]]
* [[Site.recentchanges|recentchanges]]
* [[Site.require|require]]
* [[Site.search|search]]
* [[Site.upload|upload]]
* [[Site.usercontributions|usercontributions]]
* [[Site.users|users]]
* [[Site.watchlist|watchlist]]

### Raw API interface ###

* [[Site.api|api]]
* [[Site.raw_api|raw_api]]
* [[Site.raw_index|raw_index]]
* [[Site.raw_call|raw_call]]

### Internal methods ###

* [[Site.__repr__|__repr__]]
* *(static)* [[Site._to_str|_to_str]]
* *(static)* [[Site._query_string|_query_string]]
* [[Site.handle_api_result|handle_api_result]]
* [[Site.site_init|site_init]]
* [[Site.wait_token|wait_token]]
* [[Site.wait|wait]]

## Data member reference ##

* [[Site.Pages|Pages]]
* [[Site.Categories|Categories]]
* [[Site.Images|Images]]
* [[Site.default_namespaces|default_namespaces]]

----
*This page was originally imported from the old [mwclient wiki at SourceForge](https://sourceforge.net/apps/mediawiki/mwclient/). The imported version was dated from [09:10, 25 November 2011](https://sourceforge.net/apps/mediawiki/mwclient/index.php?title=Site&oldid=84), and its only editor was Derrickcoetzee ([@dcoetzee](https://github.com/dcoetzee)).*