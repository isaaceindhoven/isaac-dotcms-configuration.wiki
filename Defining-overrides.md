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

#### Override order

TODO: tips and tricks

It is possible to define an override rule for a property in both /tomcat/conf/applications/[name of plugin] and /tomcat/conf/applications/[name of host]/[name of plugin]. So which override will win? The default override order is straightforward and is listed below (a file lower in this list will override the files above it). You can change this order or even the location of the files yourself, see the Tips and Tricks section below for more info about how to do that.

Override order for plugin configuration:

* [plugin folder]/conf/plugin.properties
* [plugin folder]/conf/pluginConfig.xml
* tomcat/conf/applications/[name of plugin]/plugin.properties
* tomcat/conf/applications/[name of plugin]/pluginConfig.xml
* [dotCMS site browser]/config/[name of plugin]/pluginConfig.xml
* tomcat/conf/applications/[name-of-host]/[name of plugin]/plugin.properties
* tomcat/conf/applications/[name-of-host]/[name of plugin]/pluginConfig.xml
* tomcat/conf/applications/[name of host]/[name of plugin]/[IP of client]/plugin.properties
* tomcat/conf/applications/[name of host]/[name of plugin]/[IP of client]/pluginConfig.xml
* tomcat/conf/applications/serverConfig.xml

Override order for host configuration:

* [dotCMS site browser]/config/hostConfig.xml
* tomcat/conf/applications/[name-of-host]/hostConfig.xml
* tomcat/conf/applications/[name of host]/[IP of client]/hostConfig.xml
* tomcat/conf/applications/serverConfig.xml

As you can see the tomcat/conf/applications/serverConfig.xml is always read last. So nothing can override the values that are defined in that file.

#### Test your overrides using the portlet

Try out some of the overrides we described above and use the portlet to see if everything works as expected.