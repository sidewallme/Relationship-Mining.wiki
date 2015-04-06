Welcome to the Relationship-Mining-using-Graph-Modularity wiki!

## Abstract  

## Materials and Methods  

### K-means Clustering  

### Modularity  
The nodes of the graph are the documents, all the documents are potentially linked to one another, the edges have weights characterizing similarity of the linked documents. {ADD}  

Steps:  
1. Feature selection  
2. Context Vector and weight construction  
3. Normalization  
4. Adjacency Matrix by M* transpose(M)  
5. Graph modularity algorithm (running time: O((m+n)n)) based on [3] (modify this later)  

## Results  

### K-means  

### Graph Modularity  
#### Text (Osteoporosis & Calcium)

[Text Clustering result {relation-id : [article id + context]}](https://github.com/sidewallme/Relationship-Mining-using-Graph-Modularity/blob/master/result/resultOfMod.csv)  
[Short version](https://github.com/sidewallme/Relationship-Mining-using-Graph-Modularity/blob/master/result/abstract.csv)

#### Network Visualization  
![zoom-in](https://github.com/sidewallme/Relationship-Mining-using-Graph-Modularity/blob/master/plots/zoomin.png)

![3D](https://github.com/sidewallme/Relationship-Mining-using-Graph-Modularity/blob/master/plots/3d.png)

![zoom-out](https://github.com/sidewallme/Relationship-Mining-using-Graph-Modularity/blob/master/plots/zoomout.png)




## References  
[[1](https://github.com/sidewallme/Relationship-Mining-using-Graph-Modularity/blob/master/papers/PhysRevE.70.066111.pdf)] Clauset, A., Newman, M. E., & Moore, C. (2004). Finding community structure in very large networks. Physical review E, 70(6), 066111.  
[[2](https://github.com/sidewallme/Relationship-Mining-using-Graph-Modularity/blob/master/papers/PNAS-2006-Newman-8577-82.pdf)] Newman, M. E. (2006). Modularity and community structure in networks. Proceedings of the National Academy of Sciences, 103(23), 8577-8582.  
[[3](https://github.com/sidewallme/Relationship-Mining-using-Graph-Modularity/blob/master/papers/1.0309508v1.pdf)] Newman, M. E. (2004). Fast algorithm for detecting community structure in networks. Physical review E, 69(6), 066133.  
  