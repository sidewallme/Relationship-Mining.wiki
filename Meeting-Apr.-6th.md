#### <center>By Jiarui Xu (jxu57@illinois.edu) </center>
### Last time's meeting on [Modularity](https://github.com/sidewallme/Relationship-Mining/wiki)  

### Similar projects list: [link](https://github.com/sidewallme/Relationship-Mining/wiki/meeting-03.30)(keep updating)  
### Some related papers:  
1.Use Modularity to do document clustering:  
[Clustering and Classification in Text Collections Using Graph Modularity](https://github.com/sidewallme/Relationship-Mining/blob/master/papers/1105.5789%20(1).pdf)  

2.Use Small World Communities(actually Modularity):  
[Document Clustering using Small World Communities](https://github.com/sidewallme/Relationship-Mining/blob/master/papers/0c960524ad5c9eb950000000.pdf)  

3.Apply Graph Clustering methods on PubMed databases:  
[PuReD-MCL: a graph-based PubMed document clustering methodology](https://github.com/sidewallme/Relationship-Mining/blob/master/papers/Bioinformatics-2008-Theodosiou-1935-41.pdf)  

### Problems from last meeting:  
**1**.Word Frequency is not good enough to computer the similarity between two PubMed papers (direction, synonyms etc.):  
**Solution:** Use Latent semantic analysis (LSA) or PLSA to compute the similarity, taking direction into consideration.  

**2**.How to represent a cluster? What do we use to describe the relationship?  
**Solution:** Paper[[3](https://github.com/sidewallme/Relationship-Mining/blob/master/papers/Bioinformatics-2008-Theodosiou-1935-41.pdf)] provides a way: 
> Each cluster and included documents are annotated using the document titles and a selected number of MeSH terms and chemical substances.  

### Proposal:
**1**:Use modified LSA to computer the text similarity (as weight of the edge between nodes)  
**2**:Use [Fast Algorithm](https://github.com/sidewallme/Relationship-Mining/blob/master/papers/1.0309508v1.pdf) to clustering the nodes into different clusters  
**3**:Use Paper[[3](https://github.com/sidewallme/Relationship-Mining/blob/master/papers/Bioinformatics-2008-Theodosiou-1935-41.pdf)]'s method on annotating the clusters  