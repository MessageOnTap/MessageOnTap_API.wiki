## Introduction

Trigger is an important concept which requires developers to understand in the MessageOnTap framework. It describes the conditions that incoming data should satisfy to activate related plugins. In MessageOnTap, developers can customize their own trigger. 

## Trigger Class
The following are fields that Trigger class contains:

```java
	//Trigger.java
    private String triggerName;

    private Set<String> mMadatoryTags;

    private Set<String> mOptionalTags;

    private Set<Constraint> mConstraints;

    private ParseTree.Mood mMood;

    private ParseTree.Direction mDirection;

    private String mPackageName; //TODO: Plugin Id
```