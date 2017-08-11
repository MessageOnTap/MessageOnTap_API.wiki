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