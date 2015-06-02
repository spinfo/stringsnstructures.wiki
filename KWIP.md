# Keyword in Phrase Processing

This module is based mostly on lucene.

Prerequisite: Each sentence has to be 1 line of text delimited by "$".

## Index construction
The lucene [Analyzer](http://lucene.apache.org/core/4_6_1/core/org/apache/lucene/analysis/Analyzer.html) tokenizes each sentence.

To build the index, we define each token to be one document. The token's context (=sentence) is associates with it.

Conceptionally, this is what a document in the index looks like:

| Field | Value |
|-------|--------|
| Text | liest |
| Context | Peter liest ein rotes Buch$ |
| Source | 0 |

(source = sentence number)

Of course, tokens occur several times in the corpus, but they are each separate documents in terms of the lucene index (because of their different contexts).

## Determination of Types

We define types as an abstract entity on the meta-plane, whereas tokens are the concrete realizations of one type. 

Lucene is used to query the index for each type to determine the sentences, in which the type occurs (= the single tokens). For the following processing steps, each type constitutes a "unit" of analysis. A type together with all its tokens (sentences) is then 1 document.
