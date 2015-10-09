Tagged records may be queried using Domain Specific Query Language (DSQL) by combining tags with standard Ruby boolean algebra operators. For example:

* _query_ Primate
* _query_ !Primate
* _query_ Primate|Bat|Cartilaginous_fish
* _query_ (Primate|Fish)&Pet
* _query_ Primate&!Pet
* _query_ Primate&!(Pet|Zoo)

where:

`(` and `)` combine logic according to order of evaluation.

`&` and `|` are logical operators. `A & B` represents logical intersection matching only items tagged with both A and B. `A | B` represents logical union matching any items tagged with either A or B or both.

`!` is the negation operator. `!A` represents anything not tagged with A.