![](https://github.com/adamyi/MessageOnTap_API/blob/master/images/session.jpg)
# Usage
```java
 @Override
    protected void initNewSession(long sid, HashMap<String, Object> params) throws Exception {
        Log.e(TAG, "Session created here!");
        Log.e(TAG, JSONUtils.hashMapToString(params));
        // TID is something we might need to implement stateflow inside a plugin.

        /*
         * Divide all triggers into two groups, those whose message contains a whole DocName
         * and those whose message only contains terms like doc or file.
         * No matter which group was triggered, plugin is requested to query twice. In the first time
         * the root is DocName, and in the second time the root is DocUrl.
         * The difference between two groups is, if the message contains DocName, plugin have to
         * query all the user's DocNames, and judge whether the message contains one of them, after that can
         * the plugin step forward.
         */
        if (triggerListHasName.contains((Trigger) params.get(EntityAttributes.PMS.TRIGGER_SOURCE))){
            tree1.put(sid, (ParseTree) params.get(EntityAttributes.Graph.SYNTAX_TREE));
            DocTime1.put(sid, getTimeString(params));
            treeForSearch1.put(sid, AddNameRoot(tree1.get(sid), ALL_DOCNAME_ROOT_ID, DocTime1.get(sid), tag_time));
            params.remove(EntityAttributes.Graph.SYNTAX_TREE);
            params.put(EntityAttributes.Graph.SYNTAX_TREE, treeForSearch1);
            tidFindAllDocName.put(sid, createTask(sid, MethodConstants.GRAPH_TYPE,
                    MethodConstants.GRAPH_METHOD_RETRIEVE, params));

        } else {
            tree2.put(sid, (ParseTree) params.get(EntityAttributes.Graph.SYNTAX_TREE));
            DocTime2.put(sid, getTimeString(params));
            treeForSearch2.put(sid, AddNameRoot(tree2.get(sid), FILTERED_DOCNAME_ROOT_ID,
                    DocTime2.get(sid), tag_time));
            params.remove(EntityAttributes.Graph.SYNTAX_TREE);
            params.put(EntityAttributes.Graph.SYNTAX_TREE, treeForSearch2);
            tidFindDocName.put(sid, createTask(sid, MethodConstants.GRAPH_TYPE,
                    MethodConstants.GRAPH_METHOD_RETRIEVE, params));
        }
    }
```

```java
    @Override
    protected void endSession(long sid) {
        tidFindAllDocName.remove(sid); tidFindDocName.remove(sid); tidFindUrl1.remove(sid);
        tidFindUrl2.remove(sid); tidBubble.remove(sid); tidDetails.remove(sid); tidDocSend.remove(sid);
        tree1.remove(sid); tree2.remove(sid); treeForSearch1.remove(sid); treeForSearch2.remove(sid);
        DocTime1.remove(sid); DocTime2.remove(sid); selectedDocUrl.remove(sid);
        super.endSession(sid);
    }
```
# Summary
### Fields
|DataType|Name|
|--------|----|
|String|mPackageName|
|Set&lt;long&gt;|mUncompleted|
|LongSparseArray&lt;Task&gt;|mTasks|
|long|lastTID|

### Public Constructors
|Function|
|--------|
|Session(String,Task)|
|Session(Task)|


### Public Methods
|Return Type|Function|
|-----------|--------|
|String|getPackageName()|
|void|setPackageName(String)|
|Set&lt;long&gt;|getUncompletedTaskIDs|
|boolean|isTaskCompleted(long)|
|Task|newTask(Task)|
|void|updateTaskResponse(long)|
|void|updateTaskResponse(Task)|
|Task|getTask(long)|
|void|failTask(long)|