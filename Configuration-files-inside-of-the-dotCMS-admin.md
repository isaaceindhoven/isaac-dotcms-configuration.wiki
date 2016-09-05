Until now we have only spoken about creating override files on the server's file system. The problem with this is that you cannot change the values of the configuration properties through the dotCMS admin. If you would like to enable some dotCMS users to change these values then you're out of luck. We solve this issue by leveraging the default dotCMS site browser.

In the case of plugin overrides you can create a folder "/config/[name of plugin]/" in the root of the site browser of the dotCMS admin and place a pluginConfig.xml file in there (plugin.properties does not work here, so don't use those files). There is no [name-of-host] because the host will obviously be the host the directory is created in. The values in these files will be read as well and will override the default values of the plugin itself. See "override order" below to find out what overrides what exactly.

You can do the same for host configuration. Create a folder "/config/" in the root of the site browser of the dotCMS admin and place a hostConfig.xml file in there.

Important: Make sure to remove the CMS anomymous permissions on the /config folder. If you do not do this all of the files in that folder will be visible for everbody on the internet.

Here's an example of a pluginConfig.xml file that was placed inside of dotCMS:

![](https://cloud.githubusercontent.com/assets/10976988/18240424/f03f4bce-734b-11e6-837c-4b139af61ca1.png)

Below is what we used in this example:

```xml
// This is the override for the demo.dotcms.com host for 
// the demo-plugin defined in the pluginConfig.xml in 
// /[dotCMS site browser]/config/[name of plugin]
<?xml version="1.0" encoding="UTF-8" ?>
<config>
  <testkey1>override from within dotCMS</testkey1>
  <extrakey2>extra property from within dotCMS</extrakey2>
</config>
```

Below is the result of this override (remember to click the flush button in the portlet first).

![](https://cloud.githubusercontent.com/assets/10976988/18240454/339dedee-734c-11e6-8fa9-ad44c8aabb05.png)