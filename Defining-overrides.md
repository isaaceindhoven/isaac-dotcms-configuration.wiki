#### Define the overrides you'd like to make

Below we show how the plugin can be used to fix the typical problems we presented in the why is this plugin useful section above. In the examples below we use a plugin named "demo-plugin" that has the following configuration defined in its plugin.properties file:

```
// These are the default values defined in 
// the plugins's conf/plugin.properties file 
testkey1 = testvalue1
testkey2 = testvalue2
testkey3 = testvalue3
```

The reason we're doing all of this is so that you as a developer can use the configuration name/value pairs in your code. Because the configuration plugin adds itself transparentely to dotCMS you can use the default dotCMS API's to read these values:

```java
// Java code: Reading the value of property of a plugin  
// "pluginId" with name "key" for the current host. 
APILocator.getPluginAPI().loadProperty("pluginId", "key")
 
// Velocity code: Reading the value of property of a plugin
// "pluginId" with name "key" for the current host.
$pluginapitool.loadProperty('pluginId', 'key')
```