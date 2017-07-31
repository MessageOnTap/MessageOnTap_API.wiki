# Introduction
Trigger is an important concept which requires developers to understand in the MessageOnTap framework. It describes the conditions that incoming data should satisfy to activate related plugins. In MessageOnTap, developers can customize their own trigger. 

# Usage

# Summary

### Fields
| DataType| Name|
|-----|------|
|enum| Mood |
|enum| Direction |
|enum| Relation |

### Public Constructors
|Function|Description|
|--------|-----------|
|Trigger()|No Parameters|
|Trigger ( String name, Set<Tag> pluginMadatoryTags ) |Tag Name and Keywords|
|Trigger ( String name, Set<Tag> pluginMadatoryTags ) |Tag Name and Keywords|
|Trigger ( String name, Set<Tag> pluginMadatoryTags, Set<Tag> pluginOptionalTags ) |Tag Name and Keywords|
|Trigger ( String name, Set<Tag> pluginMadatoryTags, Set<Tag> pluginOptionalTags, Set<Constraint> constraints ) |Tag Name and Keywords|
|Trigger ( String name, Set<Tag> pluginMadatoryTags, Set<Tag> pluginOptionalTags, Set<Constraint> constraints
            , ParseTree.Mood mood, ParseTree.Direction direction ) |Tag Name and Keywords|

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
