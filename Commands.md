# Command output

Command output is returned by Semantic Server as an array comprising a return code and a result.

## Return code

A return code of 0 represents success and 1 represents failure

## Result

The result type is a product of the return code.

The result of successful command execution may comprise a result value, message with supplementary details if requested.

The result of a failed command will be an error message.

# Commands

## Taxonomy Administration

### Wipe

`$ wipe`

Wipes the entire database including all taxonomies and records.

### Adding a Taxonomy

`add-taxonomy -t|--taxonomy <taxonomy-name> -d|--dag=<fix|prevent|false>`

Adds a new taxonomy with name taxonomy-name and DAG capability set to fix, prevent or false (disabled).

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

The --details flag causes the command to echo commentary on the taxonomies deleted. 

### Rename a Taxonomy

`rename-taxonomy -c|-t|--current|--taxonomy <taxonomy-name> -n|--new <new-name>`

Renames taxonomy-name to new-name providing taxonomy-name exists and new-name is different from taxonomy-name, legal and not taken by another taxonomy.

