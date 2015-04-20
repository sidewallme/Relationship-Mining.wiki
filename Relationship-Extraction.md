### Previous ways:  
1. Search for sentences as all possible relationships  
2. Select high frequency words from the sentences as feature set  
3. Build context vectors based on frequency and clustering  

### Algorithm based on dependencies:  

    Search for sentences as all possible relationships  
    For each sentence S in sentences:  
        Parse S in dependencies, get list L  
        S.relationSet = Extract(L)  
    Clustering on S.relationSet  

### Core Part:  

    Function Extract(L):  
        Find term: [Entity1, Entity2]  % First Order  
        Find terms: [Entity1, Term1], [Entity2, Term1]  % Second Order
        Find terms: [Entity1, Term1], [Entity2, Term2], [Term1, Term2]  % Third Order  
        Find terms: [Entity1, Term1], [Entity2, Term2], [Term1, Term3], [Term4, Term2] % Fourth Order  

### Advantages Over OPENIE:  

##### 1. Use grammar, instead of simply finding verbs  

###### Example:  Type II diabetes is insulin resistance  
###### This Algorithm:  
    Parsing result: [nn(diabetes-3, Type-1), nn(diabetes-3, II-2), nsubj(resistance-6, diabetes-3), cop(resistance-6, is-4), nn(resistance-6, insulin-5), root(ROOT-0, resistance-6)]  
    Relationship: nsubj[diabetes, resistance], nn[insulin, resistance]  
###### OPENIE return:  
    is (which is wrong)  
    
##### 2. Ability to extract relation from complex sentences  

###### Example:  insulin-like growth factor 1 (igf-1) is considered to be an "essential surviving factor", the level and function of which are compromised in diabetes    
###### This Algorithm:   
        Parsing result: 
        Relationship: [diabetes-compromised, [factor-compromised], insulin-factor]  

##### 3. Avoid non-dependency Relation  

###### Example: She was diagnosed with diabetes in 2005 and takes insulin since 2007  

###### This Algorithm:  

        Parsing result: 
          nsubjpass(diagnosed-3, She-1)
          auxpass(diagnosed-3, was-2)
          root(ROOT-0, diagnosed-3)
          prep(diagnosed-3, with-4)
          pobj(with-4, diabetes-5)
          prep(diabetes-5, in-6)
          pobj(in-6, 2005-7)
          cc(diagnosed-3, and-8)
          conj(diagnosed-3, takes-9)
          dobj(takes-9, insulin-10)
          prep(takes-9, since-11)
          pobj(since-11, 2007-12)

###### OPENIE:  
        takes (which is wrong)  

###  Appendix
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




###### Sample dependency list 

    insulin-like growth factor 1 (igf-1) is considered to be an "essential surviving factor", the level and function of which are compromised in diabetes    

amod(factor-3, insulin-like-1)
nn(factor-3, growth-2)
root(ROOT-0, factor-3)
nsubjpass(considered-9, 1-4)
dep(1-4, igf-1-6)
auxpass(considered-9, is-8)
rcmod(factor-3, considered-9)
aux(factor-16, to-10)
cop(factor-16, be-11)
det(factor-16, an-12)
amod(factor-16, essential-14)
nn(factor-16, surviving-15)
xcomp(considered-9, factor-16)
det(level-20, the-19)
conj(factor-16, level-20)
cc(factor-16, and-21)
conj(factor-16, function-22)
prep(factor-3, of-23)
nsubjpass(compromised-26, which-24)
auxpass(compromised-26, are-25)
pcomp(of-23, compromised-26)
prep(compromised-26, in-27)
pobj(in-27, diabetes-28)
