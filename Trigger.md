# Introduction
Trigger is an important concept which requires developers to understand in the MessageOnTap framework. It describes the conditions that incoming data should satisfy to activate related plugins. In MessageOnTap, developers can customize their own trigger. 

# Usage
Here are some examples. 

### Keyword Example
```java
//"Good Friend" Tag
String mTagName = "tagName";
Set<String> keywords = new HashSet();
keywords.add("Mike");
keywords.add("Fanglin");
keywords.add("Mars");  //Author!!!
keywords.add("Adam");
Tag mTag = new Tag():
```
### Regex Example
```java
//Number Tag
String mTagName = "tagName";
Set<String> keywords = new HashSet();
keywords.add("/^-?\d+$/");
Tag mTag = new Tag():
```

```java
//Email Tag
String mTagName = "tagName";
Set<String> keywords = new HashSet();
keywords.add("/^.+@.+$/");
Tag mTag = new Tag():
```

## Tag Constructor
### The 4 Steps
1. Set a tag name. (like "Good friends")
2. Set the keywords or Regex. (https://github.com/zeeshanu/learn-regex)
3. Create new tag with constructor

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
