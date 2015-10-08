#Basic Syntax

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

This represents the following taxonomy with 9 structured tags in 1 hierachy:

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

#Tag Administration

Tags may be updated directly or contextually via Item definition

##Direct Tag Updates

Tags defined directly remain even if all items using them are deleted.

See also [Commands > Tag Administration](https://github.com/metafacets/tagm8-vault/wiki/Commands#tag-administration)

###Adding tags

`add-tags -t taxonomy-name -s tag-syntax` adds tags to the specified taxonomy using the supplied syntax. New tags and or structure get instantiated. For example:

On the empty taxonomy mytax `add-tags -t mtax -s A,B` adds 2 folksonomy tags A and B.

`add-tags -t mtax -s A>B,C` will then make existing tag B a child of existing tag A converting these from folkonomy to structured tags and add new folkonomy C.

See also [Commands > Adding Tags](https://github.com/metafacets/tagm8-vault/wiki/Commands#adding-tags)

###Deleting tags

`delete-tags -t taxonomy-name -s tag-syntax` removes existing tags from the specified taxonomy using the supplied syntax. The identified tags get removed ignoring any supplied structure.

See also [Commands > Deleting tags](https://github.com/metafacets/tagm8-vault/wiki/Commands#deleting-tags)

###Unlinking tags

As yet there is no unlink command.

To unlink first delete then re-add without the link.

##Contextual Tag Updates

Contextually defined tags remain only as long as they are used by items.

Item definitions may reference, add and reference, or delete tags in their content lines.

See also [Commands > Item Administration and Query](https://github.com/metafacets/tagm8-vault/wiki/Commands#item-administration-and-query)

###Item Tagging

`add-item -t mytax -a myablum -i item1 -c item1 content #A,B` adds new item1 to myalbum in mytax tagged by A and B. If tags A or B don't exist they will only get used if and when they are later added.

###Item Tag Addition

`add-item -t mytax -a myablum -i item1 -c item1 content +#A,B` adds new item1 to myalbum in mytax tagged by A and B. If tags A or B don't exist they will only get added. Both tags A and B become item dependent, which means they will deleted if the last item using them is deleted.

###Item Tag Deletion

`add-item -t mytax -a myablum -i item1 -c item1 content -#A,B` adds new item1 to myalbum in mytax removing tags A and B from mytax.
