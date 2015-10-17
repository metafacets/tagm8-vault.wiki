#Structure

Tags are defined using a Domain Specific Language (DSL) where.

`Animal > Mammal`

represents Mammal as a subtype of Animal. This is interchangeable with:

`Mammal < Animal`

`Mammal > [Bat, Primate, Rodent, Marsupial]`

which is equivalent to:

`[Bat, Primate] < Mammal > [Rodent, Marsupial]`

represents 4 subtypes of Mammal. The order of the subtypes is insignificant and not preserved.

These two examples may be combined as follows:

`Animal > Mammal > [Bat, Primate, Rodent, Marsupial]`

Thus:

`<` and `>` represent domain relationships.

`[A, .. , Y]` represent type siblings. The Brackets are optional for root siblings:

`Animal > [Bird, Fish], Vehicle > [Car, Bike, Plane]` 

and for folksonomy sets:

`folk1, folk2, folk3`

More complex structures may be defined by combining these, for example:

`Animal > [Bird, Fish > [Bony fish, Cartilaginous fish], Mammal > [Bat, Primate, Rodent]], folk1, folk2, folk3`

This represents the following Taxonomy with 9 structured Tags in 1 hierarchy:

* Animal
  * Bird
  * Fish
    * Bony Fish
    * Cartilaginous fish
  * Mammal
    * Bat
    * Primate
    * Rodent

and 3 folksonomy tags:

* folk1
* folk2
* folk3

#Usage

Tags may be updated [directly](https://github.com/metafacets/tagm8-vault/wiki/Tag-Syntax#direct-tag-updates) or [contextually](https://github.com/metafacets/tagm8-vault/wiki/Tag-Syntax#contextual-tag-updates) via Item definition.

## Character substitutions

`\`  for Tag syntax parent-of operator `>`.
     
     E.g. `Animal\Mammal`

`/`  for Tag syntax child-of operator `<`.

     E.g. `Mammal/Animal`

`^`  for Item syntax new-line operator `\n`.

     E.g. `Paul Grignon^#Author,Monetary_Reform,Film_Producer`

Command line Tag Syntax uses '\' and `/` for `>` and `<` respectively to avoid conflict with OS pipe operators. Which means Item syntax uses `^` instead of `\n` for content new line.

##Direct Tag Updates

Tags defined directly remain even if all Items using them are deleted.

See also [Commands > Tag Administration and Query](https://github.com/metafacets/tagm8-vault/wiki/Commands#tag-administration-and-query)

###Adding Tags

`add_tags -t taxonomy-name -s tag-syntax` adds Tags to the specified Taxonomy using the supplied syntax. New Tags and or structure get instantiated.

The screen grab below shows Taxonomy tax1 comprising a simple hierarchy of structured tags with root tag1 and 2 folksonomy Tags tag2 and tag3. Descendant Tags are then added to tag2 using `add_tags` transforming it into a second hierarchy root as follows:

![add_tags with list_structure before and after](https://github.com/metafacets/tagm8-vault/blob/master/images/tag_add_details_with_list_before_after.PNG)

The screen grab below shows the remaining folksonomy Tag tag3 being refactored as a common leaf to both Tag hierarchies:

![add_tags with list structure before and after](https://github.com/metafacets/tagm8-vault/blob/master/images/tag_add_details_with_list_before_after_2.PNG)

See also [Commands > Adding Tags](https://github.com/metafacets/tagm8-vault/wiki/Commands#adding-tags)

###Deleting Tags

`delete_tags -t taxonomy-name -s tag-syntax` removes existing Tags from the specified Taxonomy using the supplied syntax. The identified Tags get removed ignoring any structure represented in the syntax.

See also [Commands > Deleting tags](https://github.com/metafacets/tagm8-vault/wiki/Commands#deleting-tags)

###Renaming Tags

`rename_tag -t|--taxonomy <taxonomy-name> -c|--current|--tag <current-tag-name> -n|--new <new-tag-name>` changes `current-tag-name` to `new-tag-name` in `taxonomy-name`.

See also [Commands > Rename Tag](https://github.com/metafacets/tagm8-vault/wiki/Commands#rename-tag)

###Unlinking Tags

As yet there is no unlink command.

To unlink first delete the Tags involved then re-add them without structure.

##Contextual Tag Updates

Contextually defined Tags remain only as long as they are used by Items.

Item definitions may reference, add and reference, or delete Tags in their content lines.

See also [Commands > Item Administration and Query](https://github.com/metafacets/tagm8-vault/wiki/Commands#item-administration-and-query) and [Item Syntax](https://github.com/metafacets/tagm8-vault/wiki/Item-Syntax)

###Item Tagging

`add_item -t tax1 -a alm1 -i itm3 -c "#A,B"` adds new itm3 to alm1 in tax1 tagged by A and B. If either Tags A or B don't exist in tax1 they will get added.

###Item Tag Definition

`add_item -t tax1 -a alm1 -s "itm3^+#itag1\itag1a\itag1b, #itag1b\sharedleaf^content3.1^contant3.2"` adds new itm3 to alm1 tagged by itag1b and sharedleaf. It also adds itag1, itag1a and itag1b as Item dependent Tags to tax1.

In this way Items may be used to define Tag structures which go beyond or supply context for the Tags applied to the Items themselves as illustrated in the screen grab below:

![add_item with lists before and after](https://github.com/metafacets/tagm8-vault/blob/master/images/item_add_with_lists_before_after.PNG)

At this stage the only item dependent tag used by itm3 is itag1b. Thus if itm3 is deleted only this tag is automatically deleted from tax1 as the screen grab below shows:

![item_delete with list_structure after](https://github.com/metafacets/tagm8-vault/blob/master/images/item_delete_with_list_after.PNG)

The remaining new item dependent tags itag1 and itag1a will only get removed if all subsequent items tagged by them later get deleted.

###Item Tag Deletion

`add_item -t mytax -a myablum -i item1 -c "item1 content -#A,B"` adds new item1 to myalbum in mytax removing tags A and B from mytax.