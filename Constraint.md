# Introduction
Constraint describes the relationship between two tags. 

# Usage
```java
Tag A;        //Tag A
Tag B;        //Tag B
Constraint constraint;
constraint = new Constraint(A.getTagName(), B.getTagName()
                            , Relation.CONCATENATION); //Relation.SUBORDINATE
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
|Function|Description|
|--------|-----------|
|Tag ()|No Parameters|
|Tag ( String name, Set<String> keywords )|Tag Name and Keywords|

### Public Methods
|Return Type|Function|
|--------|-----------|
|boolean|matchWord ( String word, String entity )|

### Friend Methods
|Return type|Function|
|-----------|--------|
|void|setName(String name)|
|String|getName()|
|void|setKeywordList()|
|Set|getKeywordList()| (Shoule change to Keywords)
|boolean|matchRE()|
|boolean|matchEntity(String entity)|
