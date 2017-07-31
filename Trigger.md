# Introduction
Trigger is an important concept which requires developers to understand in the MessageOnTap framework. It describes the conditions that incoming data should satisfy to activate related plugins. In MessageOnTap, developers can customize their own trigger. 

# Usage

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
