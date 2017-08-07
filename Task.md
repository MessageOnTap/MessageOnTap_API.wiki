# Usage
```java
    HashMap<Long, Long> tidFindAllDocName = new HashMap<>();

    tidFindAllDocName.put(sid, createTask(sid, MethodConstants.GRAPH_TYPE,
                    MethodConstants.GRAPH_METHOD_RETRIEVE, params));
```
# Summary
### Fields
|DataType|Name|
|--------|----|
|TaskData|data|
|int|status|
|long[]|timestamp|

### Public Constructors
|Function|
|--------|
|Task(TaskData)|


### Public Methods
|Return Type|Function|
|-----------|--------|
|TaskData|getTaskData()|
|void|setTaskData(TaskData)|
|int|getStatus()|
|long|getTimeStamp(int)|
|void|updateStatus(int)|
|void|prepareSendResponse(HashMap&lt;String,Pobject&gt;)|
|void|prepareSendResponse(String)|