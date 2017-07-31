## Introduction
In a conversation, developers might care about whether a message is an incoming or outgoing one, which might trigger different moves. 
![](https://github.com/chentc/MessageOnTap/blob/master/wiki/directionWiki.png)

## Direction
Direction contains three types: incoming message, outgoing message, and unknown. 
```java
enum Direction{
    INCOMING,
    OUTGOING,
    UNKNOWN
}
```

Developers can get it in ParseTree.