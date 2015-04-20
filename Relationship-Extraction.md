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

Advantages Over OPENIE:  

1. Use grammar, instead of simply finding verbs  

    Example:  Type II diabetes is insulin resistance  
    This Algorithm:  
        Parsing result: [nn(diabetes-3, Type-1), nn(diabetes-3, II-2), nsubj(resistance-6, diabetes-3), cop(resistance-6, is-4), nn(resistance-6, insulin-5), root(ROOT-0, resistance-6)]  
        Relationship: nsubj[diabetes, resistance], nn[insulin, resistance]  
    OPENIE return:  
        is (which is wrong)  

2. Ability to extract relation from complex sentences  

    Example:  Type II diabetes is insulin resistance  
    This Algorithm:   
        Parsing result: 
        Relationship: 





Dependency Types:  

    Bell, based in Los Angeles, makes and distributes electronic, computer and building products  
    nsubj(makes-8, Bell-1)
    nsubj(distributes-10, Bell-1)
    vmod(Bell-1, based-3)
    nn(Angeles-6, Los-5)
    prep in(based-3, Angeles-6)
    root(ROOT-0, makes-8)
    conj and(makes-8, distributes-10)
    amod(products-16, electronic-11)
    conj and(electronic-11, computer-13)
    amod(products-16, computer-13)
    conj and(electronic-11, building-15)
    amod(products-16, building-15)
    dobj(makes-8, products-16)
    dobj(distributes-10, products-16)






