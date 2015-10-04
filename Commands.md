## Taxonomy Administration

### Wipe

`$ wipe`

Wipes the entire database including all taxonomies and records.

### Adding a Taxonomy

`add-taxonomy -t|--taxonomy <taxonomy-name> -d|--dag=<fix|prevent|false>`

Adds a new taxonomy with name taxonomy-name and DAG capability set to fix, prevent or false (disabled).

### Setting a taxonomy to prevent DAG incompatibility

`dag-prevent -t|--taxonomy <taxonomy-name>`

Sets taxonomy with name taxonomy-name to prevent updates which break DAG compatibility by introducing looping tag structures.
