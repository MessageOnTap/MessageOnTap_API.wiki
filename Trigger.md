# Introduction
Trigger is an important concept which requires developers to understand in the MessageOnTap framework. It describes the conditions that incoming data should satisfy to activate related plugins. In MessageOnTap, developers can customize their own trigger. 

# Usage
```java
String triggerName = "triggerName";
Set<Tag> madantoryTagSet = new HashSet();
Set<Tag> optionalTagSet = new HashSet();
Mood requiredMood = Mood.INTERROGTIVE; //Mood.IN
```
# Summary

### Fields
| DataType| Name|
|-----|------|
|enum| Mood |
|enum| Direction |
|enum| Relation |

### Public Constructors
```java

Trigger() {}

Trigger(String name, Set<Tag> pluginMadatoryTags) {}

Trigger(String name, Set<Tag> pluginMadatoryTags, Set<Tag> pluginOptionalTags) {}

Trigger(String name, Set<Tag> pluginMadatoryTags, Set<Tag> pluginOptionalTags, 
        Set<Constraint> constraints) {}

Trigger(String name, Set<Tag> pluginMadatoryTags, Set<Tag> pluginOptionalTags, 
        Set<Constraint> constraints, ParseTree.Mood mood, ParseTree.Direction direction) {}
```
### Public Methods
|Return Type|Function|
|--------|-----------|
|boolean|matchTrigger ( ParseTree parseTree )|
