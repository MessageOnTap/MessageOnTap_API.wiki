# Introduction
We describe the speaker's tone in a sentence as Mood. Developers might care about if the sentence in a conversation is interrogative or not. 

### Examples:
#### Interrogative Mood

<img src="https://github.com/chentc/MessageOnTap/blob/master/wiki/Interrogative.png" width="50%" height="50%"/>

#### Imperative Mood

<img src = "https://github.com/chentc/MessageOnTap/blob/master/wiki/Imperative.png" width = "50%" height = "50%"/>


# Usage
Developers can get Mood in a ParseTree:
```java
Mood mMood = parseTree.getMood();
```

Developers can set Direction in a trigger.
```java
Mood mMood = Mood.INTERROGTIVE//Mood.IMPERATIVE;
Trigger mTrigger = new Trigger(name, pluginMadatoryTags, pluginOptionalTags
            , constraints
            , mMood, direction):
```

# Summary
### Type

DataType|Name
--------|----------
enum    |Mood

### Fields

|    DataType    | Field |
| ---------- | --- |
| Mood |  IMPERATIVE |
| Mood       |  INTERROGTIVE |
| Mood| OTHER|


# Fields

### IMPERATIVE
Mood.IMPERATIVE

Imperative mood in a message

### INTERROGTIVE
Mood.OUTGOING

Interrogtive mood in a message

### OTHER
Mood.OTHER

Other moods (Statement...) in a message

Direction contains three types: **incoming**, **outgoing**, and **unknown**. 


Mood contains three type:

```java
//imperative mood, interrogative mood, other mood
enum Mood{
    IMPERATIVE,
    INTERROGATIVE,
    OTHER
}
```

Developers can get the mood prediction in a ParseTree.