# Introduction
Trigger is an important concept which requires developers to understand in the MessageOnTap framework. It describes the conditions that incoming data should satisfy to activate related plugins. In MessageOnTap, developers can customize their own trigger. 

# Usage
```java
//Trigger Constructor Demo
Tag mTagA; //An exist tag
Tag mTagB; //An exist tag

//Var init
String triggerName = "triggerName";
Set<Tag> madantoryTagSet = new HashSet();
madantoryTagSet.add(mTagA);
madantoryTagSet.add(mTagB);
Set<Tag> optionalTagSet = new HashSet(); //or null
Mood requiredMood = Mood.INTERROGTIVE; //Mood.IMPERATIVE or null
Direction requiredDirection = Direction.INCOMING; //Direction.OUTGOING or null

//Constructor
Trigger mTrigger = new Trigger(triggerName, madantoryTagSet, optionalTagSet,
                               requiredMood, requiredDirection);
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
