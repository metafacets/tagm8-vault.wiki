Tagm8-vault supports 3 Domain Specific Languages (DSL) as follows:

1. [Query syntax](https://github.com/metafacets/tagm8-vault/wiki/Query-Syntax) for expressing Item queries in terms of Tag algebra.
2. [Tag syntax](https://github.com/metafacets/tagm8-vault/wiki/Tag-Syntax) for defining Tag structures.
3. [Item syntax](https://github.com/metafacets/tagm8-vault/wiki/Item-Syntax) for defining Items including their name and content which may embed Tag Syntax.

A mix of techniques are used to implement these:

* Query syntax is an internal DSL which means it leverages the Ruby language for parsing and interpreting rather than implementing its own. Here queries are expressed in terms of Tags using Ruby's set operators wherein the Tags are identified and substituted for Items which get evaluated as Ruby expressions.
* Tag syntax is implemented as a external DSL which means it has its own parser and interpretor.
* Item syntax uses a very simple parser which simply separates the Item name comprising line 1 from the remainder which representing one or more line of Item content which may also embed Tag syntax.