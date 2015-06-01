The separate modules are meant to be piped together into a workflow with the following steps:

- [[Preprocessing]]: The text to be processed has to be prepared.
- [[KWIP]]: Keyword in Phrase processing - results in a mapping between distinct types and their individual tokens.
- [[Suffix Tree|SuffixTree]]: constructs a Suffix Tree data structure from the KWIP texts.
- [[Clustering]]: uses the Suffix Tree data structure to create vector representations for types and cluster types in high dimensional space.