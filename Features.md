![Outline Data Model](https://github.com/metafacets/tagm8-vault/blob/master/Tagm8%20Model.png)

Taxonomies comprise structured tags, these are tags with parents or children or both. Otherwise there’s no difference between structured and unstructured tags. A structured tag becomes unstructured if participant links are deleted and an unstructured tag becomes structured once linked to another tag. A Taxonomy is the sum total of its tags and links, as such it may comprise numerous tag hierarchies and folksonomy tags.

Structured tags may also have many children and many parents. The only constraint is that all Taxonomies must be Directed Acyclic Graphs meaning that tag loops aren’t permitted. The server enforces this automatically either by preventing non-compliant updates or fixing existing tag structures to allow them controlled via optional dag-prevent or dag-fix taxonomy settings respectively.

Data is tagged in the form of Items which may be grouped into Albums. One or more Albums may be assigned to a given Taxonomy. Albums may be thought of as similar to Directories or Folders except that currently they cannot be nested.

Tags may be added to or deleted from their Taxonomy within the context of Items or via separate Taxonomy administration services. Tags added solely via items will be automatically removed if their source items are all deleted.

Both Taxonomy and Item services automatically handle tag renaming and deletion as internally they link to tag identifiers from which tag names as they appear in Taxonomies and Item content are generated.

Queries may be confined to a single Album, or span multiple Albums and or Taxonomies.
