# Suffix Tree Construction

A Suffix Tree is a data structure that saves all substrings of a text efficiently. A Generalized Suffix Tree does this for multiple texts. It then records at each node, in which text(s) the substring specified by its path occurs.

The GST here is built on the basis of the output of KWIP processing. A single document consists of a set of sentences that contain a specific type.

The Suffix Tree is build efficiently using an implementation of the Ukkonen Algorithm. The implementation is mainly based on [this](http://stackoverflow.com/a/9513423) description and [this](http://pastie.org/5925812) example implementation. 





