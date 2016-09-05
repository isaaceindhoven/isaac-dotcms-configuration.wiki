All the examples above described overrides for plugins. The configuration plugin also enables you to define variables for hosts directly or even for the entire system.

Variables for the entire system are defined in the /tomcat/conf/applications/serverConfig.xml file. By default there is one property there already: "environment". This variable indicates whether this dotCMS instance is a development (DEV), user acceptance test (UAT) or production (PROD) server. Important: do not remove this property because the configuration plugin depends on it! If you also use DEV, UAT and PROD instances you might want to fill in the correct environment type in this property for each dotCMS instance. You can use this property to switch to a slightly different behaviour in your Java or Velocity code depending on the value of this variable. All variables in the serverConfig.xml are available in the context of hosts and also in the context of plugins. You can see that fact in the images of the examples above: they all contains the "environment = DEV" property.

When you want to define a host specific variable create a file named "hostConfig.xml" and put it in the folder: /tomcat/conf/applications/[name of host]. You can only use the xml format and not the properties format here. Because dotCMS doesn't know about "host configuration" the configuration plugin defines its own API to enable you to read these values:

```java
// Java code: Reading the value of a property with name "key" 
// for the current host
ConfigurationService.getHostParameters().getString("key");
ConfigurationService.getHostParameters().getBoolean("key");
ConfigurationService.getHostParameters().getInt("key");
ConfigurationService.getHostParameters().getLong("key");
... etc
 
// Velocity code: Reading the value of a property with name "key" 
// for the current host
$configuration.key
```

Here's an example of an hostConfig.xml file.
```xml
// These are host variables for the demo.dotcms.com host defined 
// in the hostConfig.xml file in 
// /tomcat/conf/applications/[name of host]
<?xml version="1.0" encoding="UTF-8" ?>
<config>
  <extra-host-param>some value for this host</extra-host-param>
</config>
```

Below is the result of this hostConfig.xml file (remember to click the flush button in the portlet first). You can see that the value for extra-host-param is included outside of a specific plugin and only for the host demo.dotcms.com. You can also create client specific overrides for host configuration. This works in the same way as the client overrides for plugins.

![](https://cloud.githubusercontent.com/assets/10976988/18240399/be27cc7e-734b-11e6-8e6c-e288259fd11d.png)