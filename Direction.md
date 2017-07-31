## Introduction
In a conversation, developers might care about whether a message is an incoming or outgoing one, which might trigger different moves. 
<img src="https://github.com/chentc/MessageOnTap/blob/master/wiki/directionWiki.png" width="50%" height="50%">

## Fields
### INCOMING
Mood.INCOMING

Incoming Messages

### OUTGOING
OUTGOING

Outgoing Messages


Direction contains three types: **incoming**, **outgoing**, and **unknown**. 
```java
enum Direction{
    INCOMING,
    OUTGOING,
    UNKNOWN
}
```
## Usage
Developers can get it in ParseTree.
```java
Direction mDirection = parseTree.getDirection();
```

Developers can set Direction in a trigger.
```java
Direction mDirection = Direction.INCOMING//Direction.OUTGOING;
Trigger mTrigger = new Trigger(name, pluginMadatoryTags, pluginOptionalTags, constraints
            , mood, mDirection):
```
You can find the **Trigger Constructer** in following link: https://github.com/chentc/MessageOnTap/wiki/Trigger
