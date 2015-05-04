### Software (in progress)  
Github@PubMedReMining: https://github.com/sidewallme/PubMedReMining  
Packages: Stanford NLP (POS tagging & Parser)  

Arguments (change the public static variables in pubmedsearch.java):  

    entity1   //First Entity, e.g. "diabetes"  
    entity2   //Second Entity, e.g. "insulin"  
    limit     //Maximum number of abstracts to search, e.g. 1000000  
    qnumber   //Maximum number of related abstracts to process, e.g. 20000  

Sample output for "diabetes" and "insulin": [link](https://github.com/sidewallme/PubMedReMining/blob/master/diabetes%2Binsulin%2Bres.txt)  

### Algorithm  

    RelationshipExtraction(Entity 1, Entity 2)  
        Dependency Parsing on a subset, get Pattern set P  
        For each sentence containing E1, E2:  
             Find Pattern between (or surrounding) E1, E2:
                  Get relation R  
                  Make Tuple [R, sentence, id]  
             END  
        END  

### Explanation  
Pattern Set includes:  
1. Key Word: some words are not between E1, E2, but other location of the sentence  
2. Phrase Pattern: e.g. [is/VBZ characterized/VBN by/IN]  

### Sample Result  

**[requiring/VBG]**  
* renal transplantation in patients with **insulin** requiring **diabetes** and renal failure [781807]  
* in contrast, addison's disease in type ii pga is associated with **insulin** requiring **diabetes** and/or autoimmune thyroid disease(s) [7024719]  
* over the last four years, we have done a prospective study of **insulin** requiring **diabetes** (ird) [1959482]  
    
**[controlled/VBN]**  
* a quarter of the patients had decreased e rosettes: all of these had long-lasting, **insulin**-dependent, poorly controlled **diabetes** [316318]  
* **insulin** therapy controlled the **diabetes** mellitus [12002574]  
* a 55-year-old woman with a long-standing history of **diabetes** mellitus controlled with **insulin** was admitted under the medical unit to the royal sussex county hospital, brighton, on 27 december 1981, with a history of diarrhoea and anorexia of several weeks' duration [3968481]  
* seven patients had **diabetes** controlled by **insulin** [3953953]  
* adherence of neutrophils from dogs with type i (**insulin-dependent**) **diabetes** mellitus controlled by **insulin** administration was compared with that from control dogs [3963556]  
* twelve male patients (58 +/- 8 years, mean +/- sd), with at least a 10-year history of **diabetes** controlled by **insulin**, and seven age-matched controls (56 +/- 5 years, mean +/- sd) participated in this study [1984243]  

### Work  
1. Add direction vector  
2. Consider synonyms  
3. Consider tenses  