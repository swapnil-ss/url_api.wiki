

![](data:image/*;base64,iVBORw0KGgoAAAANSUhEUgAABLAAAAAMCAYAAAByZkTSAAABPElEQVR4Ae3YQREAIRADweNM4ghRmIMqVMyjV0Gqs6+Mudf5HAECBAgQIECAAAECBAgQIECAAIGowB/NJRYBAgQIECBAgAABAgQIECBAgACBJ2DA8ggECBAgQIAAAQIECBAgQIAAAQJpAQNWuh7hCBAgQIAAAQIECBAgQIAAAQIEDFh+gAABAgQIECBAgAABAgQIECBAIC1gwErXIxwBAgQIECBAgAABAgQIECBAgIAByw8QIECAAAECBAgQIECAAAECBAikBQxY6XqEI0CAAAECBAgQIECAAAECBAgQMGD5AQIECBAgQIAAAQIECBAgQIAAgbSAAStdj3AECBAgQIAAAQIECBAgQIAAAQIGLD9AgAABAgQIECBAgAABAgQIECCQFjBgpesRjgABAgQIECBAgAABAgQIECBA4AJ+CgKuJtGdzQAAAABJRU5ErkJggg==)

# Neo4j and Cypher queries

**OVERVIEW**

This is directed to go through all the work we have done till now which ranges from creating and merging nodes and relationships to loading our actual datasets and then querying in our database

**CREATING NODES AND RELATIONSHIPS**

       CREATE (code:Code{CodeID:"A00"})

This code above is creating a node under the label **Code** with the property **CodeID** which is "A00" in our case. So we have created a node here and now let's move to building relationships among the nodes. For that we have to create another node and then create relationships.

      CREATE (meat:Meat{Has_meat:"Cholera"})

      MATCH (code:Code{CodeID:"A00"})

      MATCH (meat:Meat{Has_meat:"Cholera"})

      CREATE (code) - [:has_meat] -> (meat)

These commands here helped us to first match the existing codes and meats in the database and then create relationship between them (with directions)

We could have done this using MERGE command in a much simpler way

     MERGE (code:Code{CodeID:"A00"})

     MERGE (meat:Meat{Has_meat:"Cholera"})

     MERGE (code) - [:has_meat] -> (meat)

What MERGE does is it matches the command with the existing database and if the nodes are not present in our database then it simply create the nodes otherwise it just matches the result and just stores it. So it basically handles the duplicates in our data when we are creating nodes and relationships in our database.

**LOADING DATASETS FROM CSV FILES**

Now we know how to create nodes and relationships in our database so we have to load data to our database from the csv file. We can do it using simple cypher queries

      USING PERIODIC COMMIT 5000

      LOAD CSV WITH HEADERS FROM "file:///ds4_transformed_Sample.cs&" AS line

      MERGE (code:Code{CodeID:line.Code})

      MERGE (Syn:Synonym{Is_known:line.Name})

      MERGE (parent:Code{CodeID:line.Parent})

      MERGE (code)-[:is_known]-> (Syn)

      MERGE (code)-[:is_child_of]-> (parent)

Here we are adding  2 lines of code , the first line is just creating batches of 5000 rows as loading all the datasets at once will take a lot of time and dividing into batches of 5000 would ensure the effective loading of the data. But even if we do this it was taking a lot of time so we added constraints to this and it made our data loading almost 10 times faster.

     CREATE CONSTRAINT ON (code:Code) ASSERT code.CodeID IS UNIQUE

So what it does is it creates a constraint on the **CodeID** property of the **code** Node which makes sure that unique nodes are created every time and it also creates indexes on the nodes which will eventually make queries faster.

**NOTE** : file:///abc.csv points to a particular folder so make sure your data is in there


**QUERIES**

Now as we have done our data loading part . So our data is stored in our database and finally we can look for queries in our database.

**Code to Synonym**

    '''
        MATCH (co:Code{CodeID:"%s"}) - [:is_known] -> (dis:Synonym)

        RETURN DISTINCT dis.Is_known

    ''', % (disease_code)

The above query matches the Disease codes to its synonyms. The first line here matches the Node where the Code ID is what we have given as our input and then find all the nodes which are related to the CODE with the relation [:is_known] which eventually is our synonyms.

Then in the next line we are returning the distinct values of synonyms which are related by the given relationship.

**Synonym to Code**

    ''' 
        
       MATCH (syn:Synonym{Is_known:"%s"}) <-[:is_known] - (disease:Code)

       RETURN DISTINCT disease.CodeID

    ''' ,% (disease_name)

The above query like the previous code matches the synonyms to the code , its just we are reversing the path of relationship of what we used in the previous query

**Code to Parent**

    '''
       MATCH(:Code{CodeID:"%s"}) - [:is_child_of*] -> (parent:Code)

       RETURN DISTINCT parent.CodeID

    ''',% (disease_code)

This code above matches the Code with all the parents of that particular node. The relation **[:is_child_of*]** matches all the nodes being covered under that relationship till it reaches the end of the loop and then it returns the distinct IDs of all the parents found in the way.

**Code to Children**

As a Code has  parents similarly it will have children as well. So in this particular query we are searching for the immediate children of a particular Code and it will be connected to the Code with the relation [:is_child_of] . So we will match all the nodes having that relationship and return the distinct IDs of the nodes

    '''
       MATCH(:Code{CodeID:"%s"}) <- [:is_child_of] - (child:Code)

       RETURN DISTINCT child.CodeID

    ''' ,% (disease_code)

**Word to Code**

Our final piece of query is to find all the synonyms or text which have a specific word in it and then return the Code and full synonym of the matched results.

     '''
      MATCH (Disease:Synonym)

      WHERE Disease.Is_known contains "%s"

      MATCH (Disease:Synonym {Is_known : Disease.Is_known}) <- [:is_known] - (disease:Code)

      WHERE disease.CodeID IS NOT NULL

      RETURN DISTINCT Disease.Is_known, disease.CodeID

     ''' ,% (word)

Here the first two lines are matching the synonyms which contains that particular word and then the next two lines are matching the synonyms with the corresponding codes of that particular synonym.

