## Problem 1: instance specific plugin configuration

Suppose we would like to override the value for testkey1 for this specific dotCMS instance. Create a file also named "plugin.properties" and place that in the folder /tomcat/conf/applications/[name of plugin]. In this example [name of plugin] is "demo-plugin" (the folder name of the plugin the property is defined in). Below is what we used in this example:

```
// This is the override for the demo-plugin for this dotCMS 
// instance defined in the plugin.properties in 
// /tomcat/conf/applications/[name of plugin]
testkey1 = instance specific value
```

When we click on the "flush" button in the portlet the override we just defined is picked up and are loaded into memory. Below is the result. You can see that the value for testkey1 is different than the default value and is used in all hosts. The override is only defined in one location and because it is outside of the plugin folder we can overwrite the entire folder with a new version of the plugin without deleting the override.

![](https://cloud.githubusercontent.com/assets/10976988/18240245/cb1dd424-734a-11e6-8a38-9ab18147e15f.png)