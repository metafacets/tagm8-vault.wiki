Structured tags support more comprehensive tag management and semantically aware query.

They do this by through tags hierarchies as in a true taxonomy.

A simple tag hierarchy might look something like this:

* Animal
  * Amphibian
  * Bird
  * Fish
    * Bony fish
    * Cartilaginous fish
    * Lampreys and Hagfishes
  * Invertebrate
  * Mammal
    * Bat
    * Carnivore
    * Marsupial
    * Primate
    * Rodent
  * Reptile

If the data items are added and tagged and follows:

* Shark A > Cartilaginous fish
* Chilean lamprey A > Lampreys and Hagfish
* Primate A > Primate
* Bat A > Bat
* Reptile A > Reptile
* Marsupial A > Marsupial

Example queries would match the following:
* _Select_ Primates and Bats and Cartilaginous fish _would match_ Shark A, Primate A and Bat A.
* _Select_ Primates _would match_ Primate A, Bat A and Marsupial A.
* _Select_ Animals excluding Fishes _would match_ Primate A, Bat A, Marsupial A and Reptile A.

The key features of the above example are that:

1. Data is only tagged by its most specific characteristics. For example, since Bat A is tagged as a Bat it does not also need to be tagged as a Mammal or an Animal.
2. Queries using more abstract tags will automatically include items with nested tags. Hence a query for Mammals picks up items tagged as Bat, Primate or Marsupial.
