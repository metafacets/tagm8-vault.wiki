As the Outline Data Model below shows the vault may contain 1 or more Taxonomies.

![Outline Data Model](https://github.com/metafacets/tagm8-vault/blob/master/images/Data%20Model%20Outline.png)

Taxonomies comprise either Structured Tags or Folksonomy Tags.

Structured Tags are Tags with parents or children or both. Otherwise there’s no difference between Structured and Unstructured Tags. A Structured Tag becomes Unstructured if participant links are deleted and an Unstructured Tag becomes Structured once linked to another Tag. A Taxonomy is the sum total of its Tags and Links, as such it may comprise numerous Tag hierarchies and Folksonomy Tags.

Structured Tags may also have many children and many parents. The only constraint is that all Taxonomies must be Directed Acyclic Graphs meaning that Tag loops aren't permitted. The server enforces this automatically either by preventing non-compliant updates or fixing existing Tag structures to allow them as specified via optional `dag-prevent` or `dag-fix` Taxonomy commands respectively.

Data is tagged in the form of Items which may be grouped into Albums. One or more Albums may be assigned to a given Taxonomy. Albums may be thought of as similar to Directories or Folders except that currently they cannot be nested.

Tags may be added to or deleted from their Taxonomy within the context of Items or via separate Taxonomy administration services. Tags added solely via items will be automatically removed if their source items are all deleted.

Both Taxonomy and Item services automatically handle Tag renaming and deletion as internally they link to Tag identifiers from which Tag names as they appear in Taxonomies and Item content are generated.

Queries may be confined to a single Album, or span multiple Albums and or Taxonomies.
