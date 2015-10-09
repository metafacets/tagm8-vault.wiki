# Command output

Command output is returned by Semantic Server as an array comprising a return code and a result.

## Return code

A return code of 0 represents success and 1 represents failure

## Result

The result type is a product of the return code.

The result of successful command execution may comprise a result value, message with supplementary details if requested.

The result of a failed command will be an error message.

# Commands

## Taxonomy Administration and Query

### Wipe

`$ wipe`

Wipes the entire database including all taxonomies and records.

### Adding a Taxonomy

`add-taxonomy -t|--taxonomy <taxonomy-name> [-d|--dag=<fix|prevent|false>]`

Adds a new taxonomy with name taxonomy-name.

Use the optional --dag flag to set DAG capability to 'fix', 'prevent' or 'false' (disabled). Unspecified, new taxonomies are by default set to 'DAG-prevent'

### Prevent DAG incompatibility

`dag-prevent -t|--taxonomy <taxonomy-name>`

Prevents taxonomy-name from accepting updates which would introduce DAG incompatibility. This effectively filters incompatible updates before they are actioned.

For example, if we have the following tag structure:

A > B > C

then this setting would prevent adding the following tag link:

C > A

### Fix DAG incompatibility

`dag-fix -t|--taxonomy <taxonomy-name>`

Fixes updates to taxonomy-name which introduce DAG incompatibility. This fixes existing taxonomy structures to allow an update which would otherwise have introduced DAG incompatibility to proceed.

For example, if we have the following tag structure:

A > B > C

then this setting would allow adding the following tag link:

C > A

by breaking the existing B > C link to leave the following tag structure:

C > A > B

### Disable DAG support

`dag-false -t|--taxonomy <taxonomy-name>`

This prevents updates which would otherwise introduce DAG compatible multiple parents.

For example, if we have the following tag structure:

A > B > C

then this setting would allow adding the following tag link:

X > B

### Get current DAG support

`dag? -t|--taxonomy <taxonomy-name>`

Returns 'prevent', 'fix' or 'false' for taxonomy-name.

### Deleting Taxonomies

`delete-taxonomies -l|--list <taxonomy-name-list> [-d|-details]`

Deletes the listed taxonomy-names.

The --details switch causes the command to echo commentary on the taxonomies deleted. 

### Rename a Taxonomy

`rename-taxonomy -c|-t|--current|--taxonomy <taxonomy-name> -n|--new <new-name>`

Renames taxonomy-name to new-name providing taxonomy-name exists and new-name is different from taxonomy-name, legal and not taken by another taxonomy.

### Count Taxonomies

`count-taxonomies [-t|--taxonomy <taxonomy-name>]`

Without the option this simply returns the number of taxonomies.

Use the optional taxonomy-name to confirm the existence of a specific taxonomy.

### List Taxonomies

`list-taxonomies [-t|--taxonomy <taxonomy-name> -r|-reverse -d|--details]`

This lists taxonomies by name sorted alphabetically by default in ascending order.

Use the optional --reverse switch to sort alphabetically in descending order.

Use the optional --details switch to supplement this list with the following columns:

* DAG setting
* Number of tags
* Number of tag hierarchies (or roots)
* Number of folksonomy tags
* Number of tag links
* Number of albums

Use the optional --taxonomy flag to limit the list to taxonomy-name.

## Tag Administration and Query

### Adding Tags

`add-tags -t|--taxonomy <taxonomy> -s|--syntax <tag-syntax> [-d|--details]`

Adds tags represented by tag-syntax to taxonomy-name. For details of this please see [Tag Syntax](https://github.com/metafacets/tagm8-vault/wiki/Tag-Syntax).

Use the --details switch to itemize the tags added.

### Deleting Tags

`delete-tags -t|--taxonomy <taxonomy-name> -l|--list <tag-list> [-b|--branch -d|--details]`

Deletes listed tags found in taxonomy-name.

Use the --branch switch to delete listed tags and their descendants. Otherwise the children of a deleted tag are connected to its parent, preserving the specific tag branches involved.

Use the --details switch to itemize the tags deleted.

## Album Administration and Query

pending

## Item Administration and Query

pending

### Query Items

pending