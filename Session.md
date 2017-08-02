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