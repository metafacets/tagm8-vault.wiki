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