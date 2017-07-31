# Introduction
We describe the speaker's tone in a sentence as Mood. Developers might care about if the sentence in a conversation is interrogative or not. 

### Examples:
#### Interrogative Mood

<img src="https://github.com/chentc/MessageOnTap/blob/master/wiki/Interrogative.png" width="50%" height="50%"/>

#### Imperative Mood

<img src = "https://github.com/chentc/MessageOnTap/blob/master/wiki/Imperative.png" width = "50%" height = "50%"/>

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