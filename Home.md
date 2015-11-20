Welcome to the vigir_pluginlib wiki!

### Notes:

How to provide new plugins of your custom package 'my_package':

1. Export your plugin:
```c++
#include <pluginlib/class_list_macros.h>
...

namespace my_namespace
{
  MyPlugin::MyPlugin()
    : base_class_namespace::PluginBaseClass()
  ...
}

PLUGINLIB_EXPORT_CLASS(my_namespace::MyPlugin, base_class_namespace::PluginBaseClass)
```

2. Create my_plugin.xml file:
```xml
<library path="lib/libmy_package">
    <class type="my_namespace::MyPlugin" base_class_type="base_class_namespace::PluginBaseClass">
        <description>
            MyPlugin: My first plugin
        </description>
    </class>
    ...
</library>
```

3. Export to ROS Package System by adding into package.xml:
```xml
...
<export>
    ...
    <base_class_package plugin="${prefix}/my_plugin.xml" />
</export>
...
```

4. Add class loader to plugin manager:
```c++
  vigir_pluginlib::PluginManager::addPluginClassLoader<PluginBaseClass>("base_class_package", "base_class_namespace::PluginBaseClass");
```

Note that there indeed no modifications of base class package needed!