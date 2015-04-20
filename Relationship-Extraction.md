Previous ways:  
1. Search for sentences as all possible relationships  
2. Select high frequency words from the sentences as feature set  
3. Build context vectors based on frequency and clustering  

Algorithm based on dependencies:  

    Search for sentences as all possible relationships  
    For each sentence S in sentences:  
        Parse S in dependencies, get list L  
        S.relationSet = Extract(L)  
    Clustering on S.relationSet  

Core Part:  

    Function Extract(L):  
        Find term: [Entity1, Entity2]  % First Order  
        Find terms: [Entity1, Term1], [Entity2, Term1]  % Second Order
        Find terms: [Entity1, Term1], [Entity2, Term2], [Term1, Term2]  % Third Order  
        Find terms: [Entity1, Term1], [Entity2, Term2], [Term1, Term3], [Term4, Term2] % Fourth Order  