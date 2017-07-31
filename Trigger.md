## Introduction

Trigger is an important concept which requires developers to understand in the MessageOnTap framework. It describes the conditions that incoming data should satisfy to activate related plugins. In MessageOnTap, developers can customize their own trigger. 

## Trigger Class
The following are fields that Trigger class contains:

```java
    //Trigger.java
    private String triggerName;

    private Set<String> madatoryTags;

    private Set<String> optionalTags;

    private Set<Constraint> constraints;

    private ParseTree.Mood mood;

    private ParseTree.Direction direction;

    private String packageName; //TODO: Plugin Id
```