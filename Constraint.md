# Introduction
Constraint describes the relationship between two tags. 

# Usage
```java
//Construct a new object of Constraint Class
Tag A;        //Tag A
Tag B;        //Tag B
Constraint constraint;
constraint = new Constraint(A.getTagName(), B.getTagName(), 
                            Relation.CONCATENATION); //Relation.SUBORDINATE
```
# Summary

### Fields
| DataType| Name|
|-----|------|
|String| TAG_ID |
|String| NAME |
|String| KEYWORD_LIST |
|String| ENTITY_NAME |

### Public Constructors
|Function|
|--------|
|Constraint ( String tagA_name, String tagB_name, Relation relation ) |
