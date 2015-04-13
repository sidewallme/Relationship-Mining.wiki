#### By Jiarui Xu (jxu57@illinois.edu)
### Last time's meeting on [Modularity](https://github.com/sidewallme/Relationship-Mining/wiki/Modularity-Clustering-(3.16-meeting))  

### Similar projects list: [link](https://github.com/sidewallme/Relationship-Mining/wiki/Similar-Projects) (keep updating)  
### Some related papers:  
1.Use Modularity to do document clustering:  
[Clustering and Classification in Text Collections Using Graph Modularity](https://github.com/sidewallme/Relationship-Mining/blob/master/papers/1105.5789%20(1).pdf)  

2.Use Small World Communities(actually Modularity):  
[Document Clustering using Small World Communities](https://github.com/sidewallme/Relationship-Mining/blob/master/papers/0c960524ad5c9eb950000000.pdf)  

3.Apply Graph Clustering methods on PubMed databases:  
[PuReD-MCL: a graph-based PubMed document clustering methodology](https://github.com/sidewallme/Relationship-Mining/blob/master/papers/Bioinformatics-2008-Theodosiou-1935-41.pdf)  

### Problems from last meeting:  
**1**.Simple Word Frequency is not good enough to compute the similarity between two PubMed papers (direction, synonyms etc.):  
**Solution:** Use Latent semantic analysis (LSA) or PLSA to compute the similarity, taking direction into consideration.  

**2**.How to represent a cluster? What do we use to describe the relationship?  
**Solution:** Paper[[3](https://github.com/sidewallme/Relationship-Mining/blob/master/papers/Bioinformatics-2008-Theodosiou-1935-41.pdf)] provides a way: 
> Each cluster and included documents are annotated using the document titles and a selected number of MeSH terms and chemical substances.  

>The scoring is based on TF.IDF (Text Frequency–Inverse Document Frequency) (Manning and Schutze, 1999), which expresses the specificity and the coverage that the terms confer to the clusters. Specificity corresponds to in-cluster frequency, i.e. the probability of a term to belong to a cluster of interest. Coverage corresponds to out-cluster frequency, i.e. the probability of a term to belong to any other cluster. The score is the product of the in-cluster and the out-cluster probability.  

>(Formulas and detailed algorithm is in Paper[[3](https://github.com/sidewallme/Relationship-Mining/blob/master/papers/Bioinformatics-2008-Theodosiou-1935-41.pdf)]  

>Consequently, a ranked list of terms is generated, according to these scores.  

### Proposal:
**1**:Use modified LSA to compute the text similarity (as weight of the edge between nodes)  
**2**:Use [Fast Algorithm](https://github.com/sidewallme/Relationship-Mining/blob/master/papers/1.0309508v1.pdf) to clustering the nodes into different clusters  
**3**:Use Paper[[3](https://github.com/sidewallme/Relationship-Mining/blob/master/papers/Bioinformatics-2008-Theodosiou-1935-41.pdf)]'s method on annotating the clusters  

___
## Relationship Mining from Cluster
1. Pre-Set relations (cause, is the treatment of, make ...)  
2. POS tagging on sentences and find co-occurrence of two entities  
3. Map verb/noun in sentences to our pre-set relations  