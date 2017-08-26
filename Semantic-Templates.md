Semantic templates specify what kind of messages a plugin deals with. Each semantic template composes of two components, meta-descriptors to capture message-level message pattern, and tags to capture phrase-level message pattern. Once a plugin is enabled, the plugin will need to register all semantic templates to the core so that next time core will use the templates to analyze upcoming instant messages. 


# Usage
```java
//Trigger Constructor Demo
Tag mTagA;                                        //An exist tag
Tag mTagB;

//Var init
String triggerName = "triggerName";
Set<Tag> madantoryTagSet = new HashSet();
Set<Tag> optionalTagSet = new HashSet();          //or null
Set<Constraint> constraintSet = new HashSet();
Mood requiredMood = Mood.INTERROGTIVE;            //Mood.IMPERATIVE or null
Direction requiredDirection = Direction.INCOMING; //Direction.OUTGOING or null


//Constraint
Constraint constraint = new Constraint(mTagA.getTagName(), mTagB.getTagName, 
                                       Relation.CONCATENATION); //Relation.SUBORDINATE
constraintSet.add(constraint);

//Must contain Madatory Tag
madantoryTagSet.add(mTagA);

//Constructor
Trigger mTrigger = new Trigger(triggerName, madantoryTagSet, optionalTagSet,
                               constraintSet, requiredMood, requiredDirection);
```
# Summary

### Constructors Fields
| DataType   | Name|
|----------|------|
|String |triggerName|
|Set <Tag> |madantoryTagSet|
|Set <Tag> |optionalTagSet|
|Set <Constraints> |constraintSet|
|enum| requiredMood |
|enum| requiredDirection |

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
