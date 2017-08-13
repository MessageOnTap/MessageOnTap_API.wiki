MessageOnTap aims to be extensible to support users as much need as possible. To accomplish this, we design MessageOnTap as a framework for developers to create intelligent plugins for instant messaging apps. An IM plugin is just a normal Android app written on top of MessageOnTap API which is mainly used to communicate with the MessageOnTap-core running on the user's phone. 

To work with the MessageOnTap framework, an IM plugin would need to set up the following: 

1. in AndroidManifest.xml.
2. in build.gradle. 
3. extends a MessageOnTapPlugin service. 

## AndroidManifest.xml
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
If you want an icon for your plugin, add this line in your code. 
```xml
<application
    ...
    android:icon="@drawable/yourIcon"
    ....
</application>
```

## build.gradle
Please remember to get the latest version of MessageOnTap!
```gradle
...
    compile 'messageontap:api:0.3.2'
...
```

## MessageOnTapPlugin Service


------
The IM plugins developed within MessageOnTap framework communicate with the MessageOnTap-Core 


<img src="https://github.com/chentc/MessageOnTap/blob/master/wiki/core_plugin_architecture.png"/>
