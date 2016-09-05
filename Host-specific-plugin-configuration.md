## Host specific plugin configuration

Let's say that we'd like to define an override for the host demo.dotcms.com. We'll override the "testkey2" property of the "demo-plugin" plugin (see image above). To do this create a file also named "plugin.properties" and place that in the folder /tomcat/conf/applications/[name of host]/[name of plugin]. In this example [name of host] is "demo.dotcms.com" (the value of the "host name" field of the host you want to create the override for). [name of plugin] again is "demo-plugin". Below is what we used in this example: 

```
// This is the override for the demo.dotcms.com host for 
// the demo-plugin defined in the plugin.properties in 
// /tomcat/conf/applications/[name of host]/[name of plugin]
testkey2 = other testvalue2
extrakey = extra value
```

Below is the result of this override (remember to click the flush button in the portlet first). You can see that the value for testkey2 is different for the two hosts and that the extrakey is only avaiable in the demo.dotcms.com host. The instance specific override of the previous example is also still visible.

![](https://cloud.githubusercontent.com/assets/10976988/18240273/fb9f947a-734a-11e6-89fd-3d2d2f0610b8.png)