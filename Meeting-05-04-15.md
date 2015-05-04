Algorithm  

    RelationshipExtraction(Entity 1, Entity 2)  
        Dependency Parsing on a subset, get Pattern set P  
        For each sentence containing E1, E2:  
             Find Pattern between (or surrounding) E1, E2:
                  Get relation R  
                  Make Tuple [R, sentence, id]  
             END  
        END  