## Introduction
In a conversation, developers might care about whether a message is an incoming or outgoing one, which might trigger different moves. 
<img src="https://github.com/chentc/MessageOnTap/blob/master/wiki/directionWiki.png" width="50%" height="50%">

## Direction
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
//edu.cmu.chimps.messageontap_api.Trigger.java
 public Trigger(String name, Set<Tag> pluginMadatoryTags, Set<Tag> pluginOptionalTags, Set<Constraint> constraints
            , ParseTree.Mood mood, ParseTree.Direction direction){
    //Trigger Setting Function
}
```

```java
Trigger mTrigger = new Trigger():
```