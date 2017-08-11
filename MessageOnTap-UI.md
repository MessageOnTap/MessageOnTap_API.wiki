The UI for MessageOnTap comes with two parts. Once the user is introduced to MessageOnTap, they will see a list of available plugins on the phone. From here, they can choose to enable them or disable them. Since each plugin will have some settings individually, users can click to see the settings page of these plugins from here as well. 


The second part of the MessageOnTap framework is related to MessageOnTap's core functionality. Plugins can follow the 

```java 
//params.put(BUBBLE_FIRST_LINE, "Show GoogleDocs name");
                    tidBubble.put(sid, createTask(sid, MethodConstants.UI_TYPE,
                            MethodConstants.UI_METHOD_SHOW_BUBBLE, params));
```

```java
params.put("Action SetText", selectedDocUrl.toString());                      //send URL
            tidDocSend.put(sid, createTask(sid, MethodConstants.ACTION_TYPE,
            MethodConstants.ACTION_METHOD_SETTEXT, params));
```