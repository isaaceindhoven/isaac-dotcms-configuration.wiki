## Client specific plugin configuration

Let's say that we'd like to define an override for the client with IP 10.211.55.2. We'll override the "testkey3" property of the "demo-plugin" plugin (see image above). To do this create another file named "plugin.properties" and place that in the folder /tomcat/conf/applications/[name of host]/[name of plugin]/[IP of client]. [name of host] and [name of plugin] are the same as in the previous example. [IP of client] is 10.211.55.2. Below is what we used in this example: 

```
// This is the override for the demo.dotcms.com host for 
// the demo-plugin and the client with IP address 10.211.55.2
// defined in the plugin.properties in 
// /tomcat/conf/applications/[name of host]/[name of plugin]/[IP of client]
testkey3 = other testvalue3
```

Below is the result of this override (remember to click the flush button in the portlet first). You can see that the value for testkey3 is different for the demo.dotcms.com host than in the previous examples. If the same portlet would be viewed from another client (with another IP address) the value would be the same as in the previous example. Only this client will see this value for testkey3 for the host demo.dotcms.com and the plugin it is defined in.

![](https://cloud.githubusercontent.com/assets/10976988/18240320/32b67f14-734b-11e6-8154-c1f61e95dc70.png)

TODO tips and tricks section

By default the configuration plugin only supports client overrides per host & plugin basis, so you cannot define an override for a specific client for all hosts in one place (like in the instance specfic override). However: adding this functionality is relatively simple and you can read more about it in the Tips and Tricks section.

The client specific overrides are only used if the global "environment" property defined in /tomcat/conf/applications/serverConfig.xml has the value DEV. This is because we only want to use client exceptions for development dotCMS instances to prevent production issues. See "host configuration" below for more information about this environment variable.