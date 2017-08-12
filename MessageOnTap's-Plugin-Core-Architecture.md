MessageOnTap aims to be extensible to support users as much need as possible. To accomplish this, we design MessageOnTap as a framework for developers to create intelligent plugins for instant messaging apps. An IM plugin is just a normal Android app written on top of MessageOnTap API which is mainly used to communicate with the MessageOnTap-core running on the user's phone. 

To work with the MessageOnTap framework, an IM plugin would need to set up the following: 

1. in AndroidManifest.xml.
2. in build.gradle. 
3. extends a MessageOnTapPlugin service. 

------
The IM plugins developed within MessageOnTap framework communicates with the MessageOnTap-core 


<img src="https://github.com/chentc/MessageOnTap/blob/master/wiki/core_plugin_architecture.jpg" width="80%" height="80%"/>
