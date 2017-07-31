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

Developers can get it in ParseTree.