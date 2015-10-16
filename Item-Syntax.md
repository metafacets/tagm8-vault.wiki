#Structure

Items (records) may be defined using a Domain Specific Language (DSL).

Items definitions comprise a name and optionally one or more lines of content.

This content may reference existing tags within the parent taxonomy, or it may specify tags to be added or removed from this. All such tags mentioned with the content will "tag" the item itself. The system registers tags which are added through an item as dependent for their existence on the source item. Thus if that item is later deleted such tags will also be deleted from the taxonomy. Please refer to the Delete Tag documentation for the specific results of tag deletion.

Item syntax is as follows:

`title\ncontent line 1\n .. \ncontent line n`

Content lines may optionally include [Contextual Item Tag Syntax](https://github.com/metafacets/tagm8-vault/wiki/Tag-Syntax#contextual-tag-updates) as in the example below:

`Paul Grignon\n#Author,Monetary_Reform,Film_Producer website www.digitalcoin.info`

# Usage

## Character substitutions

`\`  for Tag syntax parent-of operator `>`.
     
     E.g. `Animal\Mammal`

`/`  for Tag syntax child-of operator `<`.

     E.g. `Mammal/Animal`

`^`  for Item syntax new-line operator `\n`.

     E.g. `Paul Grignon^#Author,Monetary_Reform,Film_Producer`

Since command line Tag Syntax uses '\' and `/` for `>` and `<` respectively to avoid conflict with OS pipe operators its also necessary to use `^` instead of `\n` for Item content new line.

Be sure to wrap command-line Item syntax within double quotes as shown in the examples below:

## Examples

The example above may be expressed using any of the following command variants:

`add_item -t mytax -a myalbum -s "Paul Grignon\n#Author,Monetary_Reform,Film_Producer website www.digitalcoin.info"`

`add_item -t mytax -a myalbum -i "Paul Grignon" -c "#Author,Monetary_Reform,Film_Producer website www.digitalcoin.info"`

The example below adds item1 with 2 content lines 1 to myalbum in mytax. It tags item1 with 4 tags, 3 of which (iroot, ibranch1, and ibranch2) are dependent on item usage for their existence:

`add_item -t mytax -a myalbum -s "item1\n+#ibranch1/iroot\ibranch2 #tag1^content line1^content line2"`

See also [Command > Item Administration and Query](https://github.com/metafacets/tagm8-vault/wiki/Commands#item-administration-and-query)