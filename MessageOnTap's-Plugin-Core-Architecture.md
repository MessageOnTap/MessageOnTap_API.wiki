MessageOnTap aims to be extensible to support users as much need as possible. To accomplish this, we design MessageOnTap as a framework for developers to create intelligent plugins for instant messaging apps. An IM plugin is just a normal Android app written on top of MessageOnTap API which is mainly used to communicate with the MessageOnTap-core running on the user's phone. 

To work with the MessageOnTap framework, an IM plugin would need to set up the following: 

1. in AndroidManifest.xml.
2. in build.gradle. 
3. extends a MessageOnTapPlugin service. 


# build.gradle
Please remember to get the latest version of MessageOnTap!
```gradle
...
    compile 'messageontap:api:0.3.2'
...
```

# AndroidManifest.xml
Your app must declare your plugin service with an intent-filter in its manifest. You can choose your own service name; in the following example, it is "SamplePlugin"
```xml
<service android:name=".SamplePlugin"
    android:label="@string/plugin_title">
    <intent-filter>
        <action android:name="edu.cmu.chimps.messageontap_prototype.Plugin" />
    </intent-filter>
    <meta-data android:name="description"
        android:value="@string/plugin_description" />
    <meta-data android:name="settingsActivity"
        android:value=".SamplePluginSettingsActivity" />
</service>
```
If you want an icon for your plugin, you may put your icon file in folder res/drawable and add this line in your code. 
```xml
<application
    android:icon="@drawable/yourIcon"
    ....
</application>
```


# MessageOnTapPlugin Service
There are five steps for creating a new MessageOnTapPlugin Service in your plugin:
1. Initialize the plugin with PluginData
2. Initialize A New Session
3. Now Create A New Task
4. Handle the Task Respond
5. End Session

## Initialize the plugin with PluginData
The iPluginData() will pass two parameters to PluginManager: 
- Customized tags defined by developers
- The trigger which will activate the function of this plugin
```java
public static final String TAG = "SmartContacts";

/**
 * Initialize Plugin Data. 
 * Plugin can set up one or more semantic templates to 
 * recognize corresponding number message pattern. 
 * @return PluginData containing the trigger
 */
@Override
protected PluginData iPluginData() {
    Log.i(TAG, "Initializing plugin data...");

    // All the semantic templates in this plugin.
    Set<SemanticTemplate> semanticTemplates = new HashSet<>();    
   
    //Create Tag List
    Set<Tag> tagsPhoneNumberMadatory = new HashSet<>();
    tagsPhoneNumber.add(new Tag(COMMON_TAG.PHONE_NUMBER, ""));
  
    
	Set<Tag> tagsPhoneNumberOptional = new HashSet<>();
    tagsPhoneNumberOptional.add(new Tag(COMMON_TAG.PERSON_NAME), "");

    Set<String> tagsPhoneNumberRequest = new HashSet<>();
    tagsPhoneNumberRequest.add("phone");
    tagsPhoneNumberRequest.add("number");
    tagsPhoneNumberRequest.add("phone number");

    Set<Tag> tagsPhoneNumberKeyword = new HashSet<>();
    tagsPhoneNumberKeyword.add(new Tag(COMMON_TAG.PERSON_NAME),"");
    tagsPhoneNumberKeyword.add(new Tag("phone number keyword"), phoneNumberKeyword);

    // A semantic template that matches any messages that contain a phone number. 
    semanticTemplates
             .add(
             new SemanticTemplate("phone number mandatory",tagsPhoneNumberMadatory), 
             new SemanticTemplate("phone number optional", tagsPhoneNumberOptional),
             Direction.INCOMING
      );
    // A semantic template that matches any messages that contain a name and a keyword indicating a phone number. 
    semanticTemplates
             .add(
             new SemanticTemplate("phone number request mandatory", tagsPhoneNumberRequest), 
             null, 
             Direction.INCOMING, 
             Mood.INTERROGTIVE
    );

    return new PluginData().semanticTemplate
            (toJson(semanticTemplates,TYPE_SEMANTIC_TEMPLATES));
}
```

## Initialize A New [Session](https://github.com/chentc/MessageOnTap/wiki/Session)

```java
@Override
protected void initNewSession(long sid, HashMap<String, Object> params) throws Exception {
    Log.e(TAG, "Session created here!");
    Log.e(TAG, JSONUtils.hashMapToString(params));
    Log.e(TAG, "parse tree: " + ((ParseTree) JSONUtils.jsonToSimpleObject((String) params.get("tree")
                                               , JSONUtils.TYPE_PARSE_TREE)).toString());
    HashMap<String, Object> reqParams = new HashMap<>();
    reqParams.put("key1", "value1");
    reqParams.put("key2", "value2");
    reqParams.put("key3", "value3");
    // TID is something we might need to implement stateflow inside a plugin.
    long tid = createTask(sid, MethodConstants.PMS_TYPE, "test", params);
}
```

## Now Create A New [Task](https://github.com/chentc/MessageOnTap/wiki/Task)
With a task, you can easily connect make: 
- User Interface showing on user's phone
- Actions such as making phone call and replying messages
- PersonGraph Search to get multi-source Personal data

```java
//Example of Showing UI
long sid = SESSION_ID;
createTask(sid, MethodConstants.UI_TYPE,
                MethodConstants.UI_METHOD_SHOW_BUBBLE, params);
```

```java
//Example of Action Retrieve
long sid = SESSION_ID;
MethodConstants.ACTION_TYPE,
            MethodConstants.ACTION_METHOD_SETTEXT, params)
```

```java
//Example of Personal Graph Retrieve
long sid = SESSION_ID;
params.put(ServiceAttributes.Graph.SYNTAX_TREE,
                    JSONUtils.simpleObjectToJson(treeForSearch1.get(sid), JSONUtils.TYPE_PARSE_TREE));
createTask(sid, MethodConstants.GRAPH_TYPE, 
           MethodConstants.GRAPH_METHOD_RETRIEVE, params);
```
##### Notice
The SESSION_ID above should be the same with the long value as you call the initSession() function.

## Handle the Task Respond
After a task is finished, the function newTaskResponded() will be called. Developers can choose to create a new task again or end this session.
```java
@Override
protected void newTaskResponded(long sid, long tid, HashMap<String, Object> params) throws Exception {
    Log.e(TAG, "Got task response!");
    Log.e(TAG, JSONUtils.hashMapToString(params));
    Log.e(TAG, "Ending session " + sid);
    endSession(sid);
    Log.e(TAG, "Session ended");
}
```

## End Session
If your plugin finished all the tasks and ready for the next time of trigger match, call endSession(long sid) to end the current session. 
```java
long sid = SESSION_ID;
endSession(sid);
```
------
The IM plugins developed within MessageOnTap framework communicate with the MessageOnTap-Core 


<img src="https://github.com/chentc/MessageOnTap/blob/master/wiki/core_plugin_architecture.png"/>
