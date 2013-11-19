A **Page** object represents a page on a site, including mainspace pages, project pages, category and file description pages, interface pages, and so on. It has two subclasses, [[Category]] and [[Image]], for categories and files in particular. Page objects are most easily retrieved from the [[Site.Pages]] collection:

```python
page = site.Pages['Apple']
```

Once retrieved, the most common operation to perform with a page is to edit it, as in this example that moves a page from one category to another:

```python
text = page.edit()
text = text.replace('<nowiki>[[Category:Apples]]</nowiki>', '<nowiki>[[Category:Pears]]</nowiki>')
page.save(text, summary='Moved from category Apples to category Pears')
```

Deletion, moving, and purging of pages is also supported. Many lists related to a page can be retrieved, such as links to and from a page, categories, and the revision history. Many properties of the page are available through its public data members.

## Method reference

* *(constructor)* [[Page.__init__]]
* [[Page.edit]]
* [[Page.save]]
* [[Page.can]]
* [[Page.delete]]
* [[Page.get_expanded]]
* [[Page.move]]
* [[Page.purge]]

### List methods

* [[Page.backlinks]]
* [[Page.categories]]
* [[Page.embeddedin]]
* [[Page.extlinks]]
* [[Page.images]]
* [[Page.langlinks]]
* [[Page.links]]
* [[Page.revisions]]
* [[Page.templates]]

### Internal methods

* [[Page.__repr__]]
* [[Page.__unicode__]]
* *(static)* [[Page.strip_namespace]]
* *(static)* [[Page.normalize_title]]
* [[Page.get_token]]
* [[Page.handle_edit_error]]

## Data member reference

* [[Page.site]]
* [[Page.name]]
* [[Page.namespace]]
* [[Page.touched]]
* [[Page.revision]]
* [[Page.exists]]
* [[Page.length]]
* [[Page.protection]]
* [[Page.redirect]]
* [[Page.last_rev_time]]
* [[Page.edit_time]]

[[Category:Classes]]

----
*This page was originally imported from the old [mwclient wiki at SourceForge](https://sourceforge.net/apps/mediawiki/mwclient/). The imported version was dated from [01:54, 6 February 2012](https://sourceforge.net/apps/mediawiki/mwclient/index.php?title=Page&oldid=100), and its only editor was Derrickcoetzee ([@dcoetzee](https://github.com/dcoetzee)).*