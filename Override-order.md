### Override order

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

### Test your overrides using the portlet

Try out some of the overrides we described above and use the portlet to see if everything works as expected.