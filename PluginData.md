PluginData is the data which need to pass to PluginManagerService when the plugin is installed. 

# Usage
```java
new PluginData()
    .tagSet(JSONUtils.simpleObjectToJson(tagList, Globals.TYPE_TAG_SET))
    .triggerSet(JSONUtils.simpleObjectToJson(triggerArrayList, 
                Globals.TYPE_TRIGGER_SET));

```

# Summary
## Fields
|DataType|Name|
|--------|----|
|||