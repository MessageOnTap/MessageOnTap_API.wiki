TaskData describes a task.
# Summary
### Fields
|DataType|Name|
|--------|----|
|String|KeY_SID|
|String|KEY_TID|
|String|KEY_CONTENT|
|String|KEY_TYPE|
|String|KEY_METHOD|
|long|mSID|
|long|mTID|
|String|mContent|
|String|mType|
|String|mMethod|
|Creator&lt;TaskData&gt;|CREATOR|


### Public Constructors
|Function|
|--------|
|TaskData|



### Public Methods
|Return Type|Function|
|-----------|--------|
|long|sid()|
|long|tid()|
|TaskData|tid(long)|
|TaskData|sid(long)|
|String|content()|
|TaskData|content(String)|
|String|type()|
|TaskData|type(String)|
|String|method()|
|TaskData|method(String)|
|JSONObject|serialize()|
|void|deserialize(JSONObject)|
|Bundle|toBundle()|
|void|fromBundle(Bundle)|
|void|writeToParcel(Parcel,int)|
|int|describeContents()|
|boolean|equals(Object)|
|boolean|equals(TaskData,TaskData)|
|String|toString()|
|int|hashCode()|
|void|clean()|