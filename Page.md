A **Page** object represents a page on a site, including mainspace pages, project pages, category and file description pages, interface pages, and so on. It has two subclasses, [[Category]] and [[Image]], for categories and files in particular. Page objects are most easily retrieved from the [[Site.Pages]] collection:

```python
page = site.Pages['Apple']
```

Once retrieved, the most common operation to perform with a page is to edit it, as in this example that moves a page from one category to another:

```python
text = page.text()
text = text.replace('<nowiki>[[Category:Apples]]</nowiki>', '<nowiki>[[Category:Pears]]</nowiki>')
page.save(text, summary='Moved from category Apples to category Pears')
```

Deletion, moving, and purging of pages is also supported. Many lists related to a page can be retrieved, such as links to and from a page, categories, and the revision history. Many properties of the page are available through its public data members.

## Method reference

* [\__init__](Page.__init__) *(constructor)*
* [text](Page.text)
* [save](Page.save)
* [can](Page.can)
* [delete](Page.delete)
* [get_expanded](Page.get_expanded)
* [move](Page.move)
* [purge](Page.purge)

### List methods

* [backlinks](Page.backlinks)
* [categories](Page.categories)
* [embeddedin](Page.embeddedin)
* [extlinks](Page.extlinks)
* [images](Page.images)
* [langlinks](Page.langlinks)
* [links](Page.links)
* [revisions](Page.revisions)
* [templates](Page.templates)

### Internal methods

* [\__repr__](Page.__repr__)
* [\__unicode__](Page.__unicode__)
* [strip_namespace](Page.strip_namespace) *(static)*
* [normalize_title](Page.normalize_title) *(static)*
* [get_token](Page.get_token)
* [handle_edit_error](Page.handle_edit_error)

## Data member reference

* [site](Page.site)
* [name](Page.name)
* [namespace](Page.namespace)
* [touched](Page.touched)
* [revision](Page.revision)
* [exists](Page.exists)
* [length](Page.length)
* [protection](Page.protection)
* [redirect](Page.redirect)
* [last_rev_time](Page.last_rev_time)
* [edit_time](Page.edit_time)
* [pageid](Page.pageid)

----
*This page was originally imported from the old [mwclient wiki at SourceForge](https://sourceforge.net/apps/mediawiki/mwclient/). The imported version was dated from [01:54, 6 February 2012](https://sourceforge.net/apps/mediawiki/mwclient/index.php?title=Page&oldid=100), and its only editor was Derrickcoetzee ([@dcoetzee](https://github.com/dcoetzee)).*