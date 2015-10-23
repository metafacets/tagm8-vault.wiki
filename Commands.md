# Conventions

Commands conform to the Ruby snake_case idiom.

Command output is returned by Semantic Server as an array comprising a return code and a result.

## Return code

A return code of 0 represents success and 1 represents failure

## Result

The result type is a product of the return code.

The result of successful command execution may comprise a result value, message with supplementary details if requested.

The result of a failed command will be an error message.

## Verification

The results of commands are automatically verified after execution wherever possible. This uses a defensive programming implementation strategy.

Thus if a Taxonomy, Tag, Album or Item are reported as having been added, deleted or renamed this will have been automatically confirmed after execution.

# Summary

| [Domain Specific Language](https://github.com/metafacets/tagm8-vault/wiki/Domain-Specific-Languages) |
| ------------------------ |
| [Item syntax](https://github.com/metafacets/tagm8-vault/wiki/Item-Syntax) |
| [Tag syntax](https://github.com/metafacets/tagm8-vault/wiki/Tag-Syntax) |
| [Query Syntax](https://github.com/metafacets/tagm8-vault/wiki/Query-Syntax) |

| Construct | Command | Syntax |
| -------- | ------- | ------ |
| [Database](https://github.com/metafacets/tagm8-vault/wiki/Commands#database-administration) | [Wipe](https://github.com/metafacets/tagm8-vault/wiki/Commands#wipe) | `wipe` |
| [Taxonomy](https://github.com/metafacets/tagm8-vault/wiki/Commands#taxonomy-administration) |[Add](https://github.com/metafacets/tagm8-vault/wiki/Commands#adding-a-taxonomy) | `add_taxonomy -t¦--taxonomy <taxonomy-name> [-d¦--dag <fix¦prevent¦false>]` |
|          | [DAG Prevent](https://github.com/metafacets/tagm8-vault/wiki/Commands#prevent-dag-incompatibility) | `dag_prevent -t|--taxonomy <taxonomy-name>` |
|          | [DAG Fix](https://github.com/metafacets/tagm8-vault/wiki/Commands#fix-dag-incompatibility) | `dag_fix -t|--taxonomy <taxonomy-name>` |
|          | [DAG False](https://github.com/metafacets/tagm8-vault/wiki/Commands#disable-dag-support) | `dag_false -t|--taxonomy <taxonomy-name>` |
|          | [DAG?](https://github.com/metafacets/tagm8-vault/wiki/Commands#get-current-dag-support) | `dag? -t|--taxonomy <taxonomy-name>` |
|          | [Delete](https://github.com/metafacets/tagm8-vault/wiki/Commands#deleting-taxonomies) | `delete_taxonomies -l|--list <taxonomy-name-list> [-d|-details]` |
|          | [Rename](https://github.com/metafacets/tagm8-vault/wiki/Commands#rename-a-taxonomy) | `rename_taxonomy -c|-t|--current|--taxonomy <taxonomy-name> -n|--new <new-name>` |
|          | [Count](https://github.com/metafacets/tagm8-vault/wiki/Commands#count-taxonomies) | `count_taxonomies [-t|--taxonomy <taxonomy-name>]` |
|          | [List](https://github.com/metafacets/tagm8-vault/wiki/Commands#list-taxonomies) | `list_taxonomies [-t|--taxonomy <taxonomy-name> -r|-reverse -d|--details]` |
| [Tag](https://github.com/metafacets/tagm8-vault/wiki/Commands#tag-administration) | [Add](https://github.com/metafacets/tagm8-vault/wiki/Commands#adding-tags) | `add_tags -t|--taxonomy <taxonomy-name> -s|--syntax <tag-syntax> [-d|--details]` |
|     | [Delete](https://github.com/metafacets/tagm8-vault/wiki/Commands#deleting-tags) | `delete_tags -t|--taxonomy <taxonomy-name> -l|--list <tag-list> [-b|--branch -d|--details]` |
|     | [Rename](https://github.com/metafacets/tagm8-vault/wiki/Commands#rename-tag) | `rename_tag -t|--taxonomy <taxonomy-name> -c|--current|--tag <current-tag-name> -n|--new <new-tag-name>` |
|     | [Count](https://github.com/metafacets/tagm8-vault/wiki/Commands#count-tags) | `count_tags [-t|--taxonomy <taxonomy-name> -n|--name|--tag <tag-name>]` |
|     | [Count Roots](https://github.com/metafacets/tagm8-vault/wiki/Commands#count-roots) | `count_roots -t|--taxonomy <taxonomy-name>` |
|     | [Counts Folksonomies](https://github.com/metafacets/tagm8-vault/wiki/Commands#count-folksonomies) | `count_folksonomies -t|--taxonomy <taxonomy-name>` |
|     | [Count Links](https://github.com/metafacets/tagm8-vault/wiki/Commands#count-links) | `count_links -t|--taxonomy <taxonomy-name>` |
|     | [List](https://github.com/metafacets/tagm8-vault/wiki/Commands#list-tags) | `list_tags [-t|--taxonomy <taxonomy-name> -n|--name|--tag <tag> -r|-reverse -d|--details]` |
|     | [List Structure](https://github.com/metafacets/tagm8-vault/wiki/Commands#list-structure) | `list_structure -t|--taxonomy <taxonomy-name> [-r|--reverse]` |
|     | [List Ancestors](https://github.com/metafacets/tagm8-vault/wiki/Commands#list-ancestors) | `list_ancestors -t|--taxonomy <taxonomy-name> -l|--list <tag-list> [-r|--reverse]` |
|     | [List Descendants](https://github.com/metafacets/tagm8-vault/wiki/Commands#list-descendants) | `list_descendants -t|--taxonomy <taxonomy-name> -l|--list <tag-list> [-r|--reverse]` |
| [Album](https://github.com/metafacets/tagm8-vault/wiki/Commands#album-administration) | [Add](https://github.com/metafacets/tagm8-vault/wiki/Commands#add-album) | `add_album -a|--album <album-name> -t|--taxonomy <taxonomy-name>` |
|       | [Delete](https://github.com/metafacets/tagm8-vault/wiki/Commands#delete-albums) | `delete_albums -t|--taxonomy <taxonomy-name> -l|--list <album-list> [-d|--details]` |
|       | [Rename](https://github.com/metafacets/tagm8-vault/wiki/Commands#rename-album) | `rename_album -t|--taxonomy <taxonomy-name> -a|-c|--album|--current <current-album-name> -n|--new <new-album-name>` |
|       | [Count](https://github.com/metafacets/tagm8-vault/wiki/Commands#count-albums) | `count_albums [-t|--taxonomy <taxonomy-name> -a|--album <album-name>]` |
|       | [List](https://github.com/metafacets/tagm8-vault/wiki/Commands#list-albums) | `list_albums [-t|--taxonomy <taxonomy-name> -a|--album <album-name> -d|--details -r|--reverse -f|--fullnames no|bottomup|topdown]` |
| [Item](https://github.com/metafacets/tagm8-vault/wiki/Commands#item-administration-and-query) | [Add](https://github.com/metafacets/tagm8-vault/wiki/Commands#add-item) | `add_item -t|--taxonomy <taxonomy_name> -a|--album <album-name> [[-i|--item <item_name> -c|--content <item_content>]|-s|--syntax <item_syntax>]` |
|      | [Delete](https://github.com/metafacets/tagm8-vault/wiki/Commands#delete-items) | `delete_items -t|--taxonomy <taxonomy-name> -a|--album <album-name> -l|--list <item-list> [-d|--details]` |
|      | [Rename](https://github.com/metafacets/tagm8-vault/wiki/Commands#rename-item) | `rename_item -t|--taxonomy <taxonomy-name> -a|--album <album-name> -i|-c|--item|--current <current-item-name> -n|--new <new-item-name>` |
|      | [Count](https://github.com/metafacets/tagm8-vault/wiki/Commands#count-items) | `count_items [-t|--taxonomy <taxonomy-name> -a|--album <album-name> -i|--item <item-name>]` |
|      | [List](https://github.com/metafacets/tagm8-vault/wiki/Commands#list-items) | `list_items [-t|--taxonomy <taxonomy-name> -a|--album <album-name> -i|--item <item-name> -d|--details -r|--reverse -c|--content -f|--fullnames no|bottomup|topdown]` |
|      | [Query](https://github.com/metafacets/tagm8-vault/wiki/Commands#query-items) | `query [-t|--taxonomy = -a|--album -q|--query -d|--details -r|--reverse -c|--content -f|--fullnames no|bottomup|topdown]` |

# Detail

## Database Administration

### Wipe

`$ wipe`

Wipes the entire database including all Taxonomies and records held in Albums and Items.

## Taxonomy Administration

### Adding a Taxonomy

`add_taxonomy -t|--taxonomy <taxonomy-name> [-d|--dag <fix|prevent|false>]`

Adds a new Taxonomy with name taxonomy-name.

Use the optional --dag flag to set DAG capability to 'fix', 'prevent' or 'false' (disabled). Unspecified, new taxonomies are by default set to 'DAG-prevent'

![add_taxonomy with before and after list](https://github.com/metafacets/tagm8-vault/blob/master/images/taxonomy_add_with_list_before_after.PNG)

### Prevent DAG incompatibility

`dag_prevent -t|--taxonomy <taxonomy-name>`

Prevents taxonomy-name from accepting updates which would introduce DAG incompatibility. This effectively filters incompatible updates before they are actioned.

For example, if we have the following Tag structure:

A > B > C

then this setting would prevent adding the following Tag link:

C > A

### Fix DAG incompatibility

`dag_fix -t|--taxonomy <taxonomy-name>`

Fixes updates to taxonomy-name which introduce DAG incompatibility. This fixes existing Taxonomy structures to allow an update which would otherwise have introduced DAG incompatibility to proceed.

For example, if we have the following Tag structure:

A > B > C

then this setting would allow adding the following Tag link:

C > A

by breaking the existing B > C link to leave the following Tag structure:

C > A > B

### Disable DAG support

`dag_false -t|--taxonomy <taxonomy-name>`

This prevents updates which would otherwise introduce DAG compatible multiple parents.

For example, if we have the following Tag structure:

A > B > C

then this setting would allow adding the following Tag link:

X > B

### Get current DAG support

`dag? -t|--taxonomy <taxonomy-name>`

Returns 'prevent', 'fix' or 'false' for taxonomy-name.

### Deleting Taxonomies

`delete_taxonomies -l|--list <taxonomy-name-list> [-d|-details]`

Deletes the listed taxonomy-names.

Use the --details switch to itemize the Taxonomies deleted.

![delete_taxonomies with before and after list](https://github.com/metafacets/tagm8-vault/blob/master/images/taxonomy_delete_with_list_before_after.PNG)

### Rename a Taxonomy

`rename_taxonomy -c|-t|--current|--taxonomy <taxonomy-name> -n|--new <new-name>`

Renames taxonomy-name to new-name providing taxonomy-name exists and new-name is different from taxonomy-name, legal and not taken by another Taxonomy.

![rename_taxonomy with before and after list](https://github.com/metafacets/tagm8-vault/blob/master/images/taxonomy_rename_with_list_before_after.PNG)

### Count Taxonomies

`count_taxonomies [-t|--taxonomy <taxonomy-name>]`

Without the option this simply returns the number of Taxonomies.

Use the optional taxonomy-name to confirm the existence of a specific Taxonomy.

![count_taxonomies](https://github.com/metafacets/tagm8-vault/blob/master/images/taxonomy_count.PNG)

### List Taxonomies

`list_taxonomies [-t|--taxonomy <taxonomy-name> -r|-reverse -d|--details]`

This lists Taxonomies by name sorted alphabetically by default in ascending order.

Use the optional --reverse switch to sort alphabetically in descending order.

Use the optional --details switch to supplement this list with the following columns:

* DAG setting
* Number of tags
* Number of tag hierarchies (or roots)
* Number of folksonomy tags
* Number of tag links
* Number of albums

Use the optional --taxonomy flag to limit the list to taxonomy-name.

![list_taxonomies with details](https://github.com/metafacets/tagm8-vault/blob/master/images/taxonomy_list_details.PNG)

## Tag Administration

### Adding Tags

`add_tags -t|--taxonomy <taxonomy-name> -s|--syntax <tag-syntax> [-d|--details]`

Adds Tags represented by tag-syntax to taxonomy-name. For details of this please see [Tag Syntax](https://github.com/metafacets/tagm8-vault/wiki/Tag-Syntax).

Use the --details switch to itemize the Tags added.

![add_tags with details showing before and after list_structure](https://github.com/metafacets/tagm8-vault/blob/master/images/tag_add_details_with_list_before_after.PNG)

Note the usage of the command line tag syntax operator `\` in place of `>`. Also use `/` in place of `<`. These are to avoid confusion with standard command line output redirection operators.

The example below connects folksonomy tag3 to the leaves of both hierarchies, illustrating support for multiple inheritance:

![add_tags with multiple inheritance](https://github.com/metafacets/tagm8-vault/blob/master/images/tag_add_details_with_list_before_after_2.PNG)

### Deleting Tags

`delete_tags -t|--taxonomy <taxonomy-name> -l|--list <tag-list> [-b|--branch -d|--details]`

Deletes listed Tags found in taxonomy-name.

Use the --branch switch to delete listed Tags and their descendants. Otherwise the children of a deleted Tag are connected to its parent, preserving the specific Tag branches involved.

Use the --details switch to itemize the Tags deleted.

![delete_tags with details showing before and after list_structure](https://github.com/metafacets/tagm8-vault/blob/master/images/tag_delete_details_with_list_before_after.PNG)

### Rename Tag

`rename_tag -t|--taxonomy <taxonomy-name> -c|--current|--tag <current-tag-name> -n|--new <new-tag-name>`

Renames current-tag-name to new-tag-name in taxonomy-name.

Errors are raised if the current-tag-name isn't found in taxonomy-name, or if the new-tag-name is invalid, already taken or is the same as the current-tag-name.

The example below renames shared leaf Tag 'tag3' to 'sharedleaf':

![rename_tag with before and after list_structure](https://github.com/metafacets/tagm8-vault/blob/master/images/tag_rename_with_list_before_after.PNG)

### Count Tags

`count_tags [-t|--taxonomy <taxonomy-name> -n|--name|--tag <tag-name>]`

Counts Tags with tag-name if supplied in taxonomy-name if supplied.

If tag-name isn't supplied it counts Tags in taxonomy-name if supplied, or otherwise in all Taxonomies.

If taxonomy-name isn't supplied it counts tag-name if supplied in all Taxonomies.

![count_tags with list_structure](https://github.com/metafacets/tagm8-vault/blob/master/images/tag_count_with_list_before.PNG)

### Count Roots

`count_roots -t|--taxonomy <taxonomy-name>`

Counts Root Tags within taxonomy-name.

Root Tags have children but no parents. Therefore their count represents the number of hierarchies within the specified taxonomy.

The `-t|--taxonomy` flag is mandatory.

![count_roots with list_structure](https://github.com/metafacets/tagm8-vault/blob/master/images/tag_count_roots_with%20list_before.PNG)

### Count Folksonomies

`count_folksonomies -t|--taxonomy <taxonomy-name>`

Counts Folksonomy Tags within taxonomy-name.

Folksonomy Tags have no parents and no children. They are therefore unstructured tags. However they can converted to structured tags by linking with other other Tags either as children or parents via the [Add Tags Command](https://github.com/metafacets/tagm8-vault/wiki/Commands#adding-tags).

The `-t|--taxonomy` flag is mandatory.

![count_folksonomies with list_structure](https://github.com/metafacets/tagm8-vault/blob/master/images/tag_count_folksonomies_with%20list_before.PNG)

### Count Links

`count_links -t|--taxonomy <taxonomy-name>`

Counts Links between Tags within taxonomy-name. Link counts/Tag counts are a measure of the semantic richness of a Taxonomy.

The `-t|--taxonomy` flag is mandatory.

![count_links with list_structure](https://github.com/metafacets/tagm8-vault/blob/master/images/tag_count_links_with%20list_before.PNG)

### List Tags

`list_tags [-t|--taxonomy <taxonomy-name> -n|--name|--tag <tag> -r|-reverse -d|--details]`

Lists Tags with tag-name if supplied in taxonomy-name if supplied.

If tag-name isn't supplied it lists Tags in taxonomy-name if supplied, or otherwise in all Taxonomies.

If taxonomy-name isn't supplied it lists Tags with tag-name if supplied in all Taxonomies. 

Use the optional `-r|-reverse` switch to sort listed Tags in descending alphabetic order. Otherwise Tags are listed in ascending alphabetic order.

Use the `-d|--details` switch to include the following columns of Tag information in addition to name:

* Tag type (root, branch, leaf, folksonomy)
* Number of Items tagged with the given Tag
* If the Tag is Item dependent

`list_tags` outputs a results table. Use [List Structure](https://github.com/metafacets/tagm8-vault/wiki/Commands#list-structure) to show tag hierarchies.

![list_tags with details](https://github.com/metafacets/tagm8-vault/blob/master/images/tag_list_details.PNG)

### List Structure

`list_structure -t|--taxonomy <taxonomy-name> [-r|--reverse]`

List Tags showing hierarchical structure in taxonomy-name.

Use the optional `-r|--reverse` switch to order sibling Tags in descending alphabetical order. Otherwise siblings get listed in ascending alphabetic order.

The footer message reports the number of Tag hierarchies found, the total number of structured Tags found and their total link count.

![list_structure](https://github.com/metafacets/tagm8-vault/blob/master/images/tag_list_structure.PNG)

### List Ancestors

`list_ancestors -t|--taxonomy <taxonomy-name> -l|--list <tag-list> [-r|--reverse]`

Particularly useful for DAG taxonomies this lists ancestor Tags common to tag-list found in taxonomy-name.

Use the optional `-r|--reverse` switch to sort Tags listed in descending alphabetical order. Otherwise Tags get sorted in ascending alphabetic order.

The footer message reports the total number of common ancestor Tags found.

![list_ancestors with list_structure](https://github.com/metafacets/tagm8-vault/blob/master/images/tag_list_ancestors.PNG)

### List Descendants

`list_descendants -t|--taxonomy <taxonomy-name> -l|--list <tag-list> [-r|--reverse]`

Particularly useful for DAG taxonomies this lists descendant Tags common to tag-list found in taxonomy-name.

Use the optional `-r|--reverse` switch to sort Tags listed in descending alphabetical order. Otherwise Tags get sorted in ascending alphabetic order.

The footer message reports the total number of common descendant Tags found.

![list_descendants with list_ancestors](https://github.com/metafacets/tagm8-vault/blob/master/images/tag_list_descendants.PNG)

## Album Administration

### Add Album

`add_album -a|--album <album-name>  -t|--taxonomy <taxonomy-name>`

Adds album-name to taxonomy-name.

Errors are raised if album-name is invalid or already taken by taxonomy-name, and if taxonomy-name isn't found.

![add_album with list_albums before and after](https://github.com/metafacets/tagm8-vault/blob/master/images/album_add_with_list_before_after.PNG)

### Delete Albums

`delete_albums -t|--taxonomy <taxonomy-name> -l|--list <album-list> [-d|--details]`

Deletes the Albums listed in album-list found in taxonomy-name.

Use the optional `-d|--details` switch to itemize the Albums deleted.

Errors are raised if taxonomy-name isn't found, if it contains no albums, or if none of the albums listed belong to taxonomy-name.

The footer message reports how many of the total number of albums listed were found and deleted.

![delete_albums with list_albums before and after](https://github.com/metafacets/tagm8-vault/blob/master/images/album_delete_with_list_before_after.PNG)

### Rename Album

`rename_album -t|--taxonomy <taxonomy-name> -a|-c|--album|--current <current-album-name> -n|--new <new-album-name>`

Renames current-album-name as new-album-name in taxonomy-name.

Errors are raised if taxonomy-name isn't found or doesn't contain current-album-name or if new-album-name is the same as current-album-name, invalid or already in use by taxonomy-name.

![rename_album with before and after list_albums](https://github.com/metafacets/tagm8-vault/blob/master/images/album_rename_with_list_before_after.PNG)

### Count Albums

`count_albums [-t|--taxonomy <taxonomy-name> -a|--album <album-name>]`

Counts Albums with album-name if supplied in taxonomy-name if supplied.

If album-name isn't supplied it counts Albums in taxonomy-name if supplied, or otherwise in all Taxonomies.

If taxonomy-name isn't supplied it counts album-name if supplied in all Taxonomies.

![counts_albums with name](https://github.com/metafacets/tagm8-vault/blob/master/images/album_count_with_name.PNG)

### List Albums

`list_albums [-t|--taxonomy <taxonomy-name> -a|--album <album-name> -d|--details -r|--reverse -f|--fullnames no|bottomup|topdown]`

Lists Albums with album-name if supplied in taxonomy-name if supplied.

If album-name isn't supplied it lists Albums in taxonomy-name if supplied, or otherwise in all Taxonomies.

If taxonomy-name isn't supplied it lists Albums with album-name if supplied in all Taxonomies.

Use the optional `-r|-reverse` switch to sort listed Albums in descending alphabetic order. Otherwise Albums are listed in ascending alphabetic order.

Use the `-d|--details` switch to include the following columns of Album information in addition to name:

* Taxonomy name, if the `--fullnames` flag is set to `no` or unspecified.
* Item count.

Set the `--fullnames` flag for return of Albums names as follows:

* `topdown` for Album names to be fully resolved top-down = taxonomy-name.album-name
* `bottomup` for Album names to be fully resolved bottom-up = album-name.taxonomy-name
* 'no' to use unresolved Album names = album-name. This is the default.

![list_albums with topdown fully resolved names and details](https://github.com/metafacets/tagm8-vault/blob/master/images/album_list_topdown_details.PNG)

## Item Administration and Query

### Add Item

`add_item -t|--taxonomy <taxonomy_name> -a|--album <album-name> [[-i|--item <item_name> -c|--content <item_content>]|-s|--syntax <item_syntax>]`

Adds Item item-name with item-content to Album album-name.

Item content may comprise multiple lines and embed Tag syntax for [Item Tagging](https://github.com/metafacets/tagm8-vault/wiki/Tag-Syntax#item-tagging) or [Item Dependent Tag Definition](https://github.com/metafacets/tagm8-vault/wiki/Tag-Syntax#item-tag-definition).

Use the `--syntax` flag as an alternative to the combination of --item and --content flags where the first line of syntax is the item-name followed by item-content lines.

Note both taxonomy-name and album-name are required as Album names are only unique to their Taxonomy. Thus errors are raised if taxonomy-name or album-name are missing, empty or not found and if either item-name plus item-content or item-syntax are missing, invalid or item-name already taken.

Note the following requirements of item-content and item-syntax for OS command-line compliance:

* [Character Substitutions](https://github.com/metafacets/tagm8-vault/wiki/Tag-Syntax#character-substitutions)

* ensure they are double quoted.

The screen grab below adds new itm3 to alm1 tagged by itag1b and sharedleaf. It also adds itag1, itag1a and itag1b as Item dependent Tags to tax1:

![item_add with list_structure and item_list before and after](https://github.com/metafacets/tagm8-vault/blob/master/images/item_add_with_lists_before_after.PNG)

### Delete Items

`delete_items -t|--taxonomy <taxonomy-name> -a|--album <album-name> -l|--list <item-list> [-d|--details]`

Deletes the Items listed in item-list found in album-name of taxonomy-name.

Use the optional `-d|--details` switch the itemize the Items deleted.

Note both taxonomy-name and album-name are required as Album names are only unique to their Taxonomy. Thus errors are raised if either taxonomy-name or album-name are missing, empty, not found, contain no items or none of those specified in item-list.

The footer message reports how many of the total number of Items listed were found and subsequently deleted.

Item dependent Tags will get deleted when the last Item using them also gets deleted.

The example below shows Item itm3 tagged by itag1b and sharedleaf. The latter of these is the last usage of an Item dependent Tag as the `list-tags` with details shows. So when itm3 is deleted itag1b also gets deleted as the final `list-structure` confirms.

![delete_items with supporting list_structure, list_tags and list_items](https://github.com/metafacets/tagm8-vault/blob/master/images/item_delete_with_list_before_after.PNG)

### Rename Item

`rename_item -t|--taxonomy <taxonomy-name> -a|--album <album-name> -i|-c|--item|--current <current-item-name> -n|--new <new-item-name>`

Renames current-item-name to new-item-name in album-name of taxonomy-name.

Note both taxonomy-name and album-name are required as Album names are only unique to their Taxonomy. Thus errors are raised if either taxonomy-name or album-name are missing, empty, not found. Errors are also raised if current_item_name is missing, empty or not found and if new-album-name is unchanged, already taken within album-name or invalid.

![item_rename with list_items before and after](https://github.com/metafacets/tagm8-vault/blob/master/images/item_rename_with_list_before_after.PNG)

### Count Items

`count_items [-t|--taxonomy <taxonomy-name> -a|--album <album-name> -i|--item <item-name>]`

Counts Items within the supplied scope which includes none or any of taxonomy-name, album-name or item-name. So if item-name isn't supplied it counts Items within album-name if supplied and taxonomy-name if supplied. If album-name isn't supplied it counts item-name if supplied within taxonomy-name if supplied. And so on.

![item_count with list_items before](https://github.com/metafacets/tagm8-vault/blob/master/images/item_count_with_list_before.PNG)

### List Items

`list_items [-t|--taxonomy <taxonomy-name> -a|--album <album-name> -i|--item <item-name> -d|--details -r|--reverse -c|--content -f|--fullnames no|bottomup|topdown]`

Lists Items within the supplied scope which includes none or any of taxonomy-name, album-name or item-name. So if item-name isn't supplied it lists Items within album-name if supplied and taxonomy-name if supplied. If album-name isn't supplied it lists item-name if supplied within taxonomy-name if supplied. And so on.

Use the optional `-r|-reverse` switch to sort listed Items in descending alphabetic order. Otherwise Items are listed in ascending alphabetic order.

Use the `-d|--details` switch to include the following columns of Item information in addition to name:

* Taxonomy name, if the `--fullnames` flag is set to `no` or unspecified.
* Album name, if the `--fullnames` flag is set to `no` or unspecified.
* Tag count.

Set the `--fullnames` flag for return of Albums names as follows:

* `topdown` for Album names to be fully resolved top-down = taxonomy-name.album-name
* `bottomup` for Album names to be fully resolved bottom-up = album-name.taxonomy-name
* 'no' to use unresolved Album names = album-name. This is the default.

Use the `-c|--content` switch to include item content within the output.

![Various list_items outputs](https://github.com/metafacets/tagm8-vault/blob/master/images/item_list_various.PNG)

### Query Items

`query [-t|--taxonomy = <taxonomy-name> -a|--album <album-name> -q|--query <query-syntax> -d|--details -r|--reverse -c|--content -f|--fullnames no|bottomup|topdown]`

Queries Items matching query-syntax within the supplied scope which includes none or any of taxonomy-name, album-name or item-name. So if item-name isn't supplied it lists Items within album-name if supplied and taxonomy-name if supplied. If album-name isn't supplied it lists item-name if supplied within taxonomy-name if supplied. And so on.

See [Query Syntax](https://github.com/metafacets/tagm8-vault/wiki/Query-Syntax) for details of the Tag related boolean algebra it supports.

Note the following requirements of query-syntax for OS command-line compliance:

* [Character Substitutions](https://github.com/metafacets/tagm8-vault/wiki/Query-Syntax#character-substitutions)

* ensure it is double quoted.

Use the optional `-r|-reverse` switch to sort listed Items in descending alphabetic order. Otherwise Items are listed in ascending alphabetic order.

Use the `-d|--details` switch to include the following columns of Item information in addition to name:

* Taxonomy name, if the `--fullnames` flag is set to `no` or unspecified.
* Album name, if the `--fullnames` flag is set to `no` or unspecified.
* Tag count.

Set the `--fullnames` flag for return of Albums names as follows:

* `topdown` for Album names to be fully resolved top-down = taxonomy-name.album-name
* `bottomup` for Album names to be fully resolved bottom-up = album-name.taxonomy-name
* 'no' to use unresolved Album names = album-name. This is the default.

Use the `-c|--content` switch to include item content within the output.

![query_items with list_structure and list_items before](https://github.com/metafacets/tagm8-vault/blob/master/images/query%20with%20list_structure%20and%20list_items%20before.PNG)

See also [Domain Specific Languages > Query Syntax](https://github.com/metafacets/tagm8-vault/wiki/Query-Syntax)