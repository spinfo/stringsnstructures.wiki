# Suffix Tree Clustering

This component is based on the description of the "New Suffix Tree Clustering" method described by Chim & Deng 2007. The paper can be found [here](http://dl.acm.org/citation.cfm?id=1242590).

## Vector creation

According to this paper, we can directly read term frequency (which in this context is more like substring/phrase frequency) and document frequency from the nodes of a suffix tree.

tf = number of visits from a specific document at this node (i.e. how often the substring is contained in a specific document)  
df = number of different documents that visited this node (i.e. in how many different documents the substring occurs)

Now we can simply calculate tfidf with the long known formulas used in Information Retrieval. We arrive at a vector representation for each document (=type), where each component is the tfidf value of a node of the suffix tree. The dimension of the vector is n-1 because we do not count the root node.

## Clustering

Now that we have a vector representation for each type, we can use it to apply one of the several clustering algorithms. Hierarchical clustering makes more sense because we don't know how to define a threshold for flat clustering. But flat clustering (k-means) is also implemented.

### Group Average Hierarchical Agglomerative Clustering 
This is the clustering algorithm also used by Chim&Deng. It starts with each document being a single cluster and successively fuses the most similar clusters until only two clusters are left that are then combined to one single cluster. This process results in a hierarchical structure.

Similarity between clusters is calculated ...


### Neighbor Joining
Neighbor Joining (NJ) is also a kind of hierarchical clustering algorithm that has its origin in the phylogenetic tree construction. 

### k means Clustering
This is a flat clustering algorithm. 