Let's say that we'd like to use a nested XML structure as the layout of the plugin's configuration. We could write it as a dot separated key/value pair (eg keypart1.keypart2.keypart3 = value) in the default plugin.properties file, but that can become pretty hard to read when the xml structure becomes complex. That is why the configuration plugin adds a new way to define configuration in a plugin: the "pluginConfig.xml" file. You can use this file anywhere you'd normally use a plugin.properties file, you can even use both at the same time. You could override the default plugin.properties in the host specific override using this type of xml file. Below is what we used in this example:

```xml
// This is the override for the demo.dotcms.com host for 
// the demo-plugin defined in pluginConfig.xml in 
// /tomcat/conf/applications/[name of host]/[name of plugin]
<?xml version="1.0" encoding="UTF-8" ?>
<config>
  <testkey2>other xml testvalue2</testkey2>
  <extrakey>extra xml value</extrakey>
  <complexkey>
    <item>
      nested value 1
    </item>
    <item>
      nested value 2
    </item>
  </complexkey>
</config>
```

Below is the result of this override (remember to click the flush button in the portlet first). You can see that the xml file is read and displayed as dot separated name/value pairs. We added the "testkey2" and "extrakey" properties to the xml file as xml nodes. You could leave them in their own plugin.properties override file and only have the complex values in their own pluginConfig.xml file. We recommend however that you stick to one type of file, because it can get hard to keep track of all the different filetypes and different ways key/value pairs are defined.

![](https://cloud.githubusercontent.com/assets/10976988/18240355/82812fb2-734b-11e6-89c2-41b3c089871b.png)