Tagm8-vault supports 3 Domain Specific Languages (DSL) as follows:

1. [Query syntax](https://github.com/metafacets/tagm8-vault/wiki/Query-Syntax) for expressing Item queries in terms of Tag algebra.
2. [Tag syntax](https://github.com/metafacets/tagm8-vault/wiki/Tag-Syntax) for defining Tag structures.
3. [Item syntax](https://github.com/metafacets/tagm8-vault/wiki/Item-Syntax) for defining Items including their name and content which may embed Tag Syntax.

Martin Fowler in his book "Domain Specific Languages" identifies two broad types of DSL as follows:

* External DSL. Implemented outside the underlying programming language and therefore requiring its own parser and interpreter.
* Internal DSL. Implemented by leveraging features of the underlying programming language.

Tagm8-vault DSLs employ a mix of these strategies as follows:

* Query syntax is an internal DSL. Queries are expressed in terms of Tags using Ruby set operator syntax wherein the Tags are identified and substituted for Items which get evaluated as Ruby expressions.
* Tag syntax is largely implemented as a external DSL to support its unique tag hierarchy operators. Ruby array syntax is leveraged to represent siblings. Actioning the DDL once parsed leverages Taxonomy and Tag classes.
* Item syntax uses a very simple parser which simply separates the Item name comprising line 1 from the remainder representing one or more lines of Item content which may also embed Tag syntax.

Command-line usages of these is implemented using a 3rd party DSL, specifically [David Copeland's GLI gem](https://github.com/davetron5000/gli) with character substitutions for OS compatibility enabled using [GLI's flag accept syntax](https://github.com/davetron5000/gli/wiki/Declaring-flags-and-switches#examples-with-accept).