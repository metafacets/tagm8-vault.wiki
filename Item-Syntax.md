#Basic Syntax

Items (records) may be defined using a Domain Specific Language (DSL).

Items definitions comprise a name and optionally one or more lines of content.

This content may reference existing tags within the parent taxonomy, or it may specify tags to be added or removed from this. All such tags mentioned with the content will "tag" the item itself. The system registers tags which are added through an item as dependent for their existence on the source item. Thus if that item is later deleted such tags will also be deleted from the taxonomy. Please refer to the Delete Tag documentation for the specific results of tag deletion.

Item syntax is as follows:

`title\ncontent line 1\n .. \ncontent line n`

Content lines may optionally include [Contextual Item Tag Syntax](https://github.com/metafacets/tagm8-vault/wiki/Tag-Syntax#contextual-tag-updates) as in the example below:

`Paul Grignon\n#Author,Monetary_Reform,Film_Producer website www.digitalcoin.info`

#Commands

See also [Command > Item Administration and Query](https://github.com/metafacets/tagm8-vault/wiki/Commands#item-administration-and-query)

The example above may be expressed using any of the following command variants:

`add-item -t mytax -a myalbum -s "Paul Grignon\n#Author,Monetary_Reform,Film_Producer website www.digitalcoin.info"`

`add-item -t mytax -a myalbum -i "Paul Grignon" -c "#Author,Monetary_Reform,Film_Producer website www.digitalcoin.info"`