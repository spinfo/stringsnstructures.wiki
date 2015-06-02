# Keyword in Phrase Processing

This module is based mostly on lucene.

Prerequisite: Each sentence has to be 1 line of text delimited by "$".

## Index construction
The lucene [Analyzer](http://lucene.apache.org/core/4_6_1/core/org/apache/lucene/analysis/Analyzer.html) tokenizes each sentence.

To build the index, we define each token to be one [Document](https://lucene.apache.org/core/4_7_0/core/org/apache/lucene/document/Document.html) (see also [here](http://www.lucenetutorial.com/basic-concepts.html)). The token's context (=sentence) is associated with it.

Conceptionally, this is what a document in the index looks like:

| Field | Value |
|-------|--------|
| Text | liest |
| Context | Peter liest ein rotes Buch$ |
| Source | 0 |

(source = sentence number)

Of course, tokens of the same type (see below) occur several times in the corpus, but they are each treated as separate documents in terms of the lucene index (because of their different contexts).

## Determination of Types

We define types as an abstract entity on the meta-plane, whereas tokens are the concrete realizations of one type. For example, of the type "Buch" there may be 3 different tokens, like 

```
Peter liest ein rotes Buch$   
Maria liest ein grünes Buch$  
Das Buch ist alt$
```

Lucene is used to query the index for each type to determine the sentences, in which the type occurs (= the single tokens). For the following processing steps, each type constitutes a "unit" of analysis. A type together with all its tokens (sentences) is then 1 document (in our sense, not in the sense of lucene).