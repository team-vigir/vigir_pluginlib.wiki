Welcome to the vigir_pluginlib wiki!

Notes:
##  How to add new plugins of your custom package 'my_package':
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

2. Create plugin xml entry:
```xml
<library path="lib/libmy_package">
  <class type="my_namespace::MyPlugin" base_class_type="base_class_namespace::PluginBaseClass">
    <description>
      MyPlugin: My first plugin
    </description>
  </class>
</library>
```