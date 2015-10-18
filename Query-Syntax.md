# Structure

Tagged records may be queried using Domain Specific Query Language (DSQL) by combining tags with standard Ruby boolean algebra operators. For example:

`Primate`

`!Primate`

`Primate|Bat|Cartilaginous_fish`

`(Primate|Fish)&Pet`

`Primate-Pet`

`Primate-(Pet|Zoo)`

where:

`(` and `)` combine logic according to order of evaluation.

`&`, `|` and `-` are logical operators as follows:

* `A & B` represents logical intersection matching only items tagged with both A and B.
* `A | B` represents logical union matching any items tagged with either A or B or both.
* `A - B` represents logical difference matching items tagged by A but not by B.

The `!` operator isn't supported but can be evaluated instead using the difference operator. For example, given the Taxonomy A > B > C:

   `!C` = `A - B`

   `B!C` = `B - C`

# Usage

## Character substitutions

Use the following character substitutions in command-line query-syntax for compliance with OS command-line parsing.

`+`  for Tag syntax parent-of operator `&`.
     
     E.g. `Animal+Pet`

`,`  for Tag syntax child-of operator `|`.

     E.g. `Mammal,Rodent`

## Examples

The example query syntax above may be evaluated with the following commands:

`query -t mytax -a myalbum -q Primate`

`query -t mytax -a myalbum -q !Primate`

`query -t mytax -a myalbum -q Primate,Bat,Cartilaginous_fish`

`query -t mytax -a myalbum -q (Primate,Fish)+Pet`

`query -t mytax -a myalbum -q Primate+!Pet`

`query -t mytax -a myalbum -q Primate+!(Pet,Zoo)`

The taxonomy and album flags are optional, if omitted results will span albums or taxonomies.

Further command options are available to return more detailed results with or without Item content and fully resolved Item names.

See [Command > Query Items](https://github.com/metafacets/tagm8-vault/wiki/Commands#query-items) for further details.