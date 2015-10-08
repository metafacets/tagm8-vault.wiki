Tagged records may be queried using Domain Specific Query Language (DSQL) by combining tags with standard Ruby boolean algebra operators. For example:

* _query_ Primate
* _query_ !Primate
* _query_ Primate|Bat|Cartilaginous_fish
* _query_ (Primate|Fish)&Pet
* _query_ Primate&!Pet

where:

`(` and `)` combine logic according to order of evaluation.

`&` and `|` are logical operators. `A & B` represents the logical intersection matches only items tagged with both A and B. `A | B` represents logical union matches items tagged with only A, only B or both A and B.

`!` is the negation operator. `!A` represents anything not tagged with A.