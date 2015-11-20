Welcome to the vigir_pluginlib wiki!

Notes:
##  How to add new plugins:
1. Export plugin:
    #include <pluginlib/class_list_macros.h>
    
    namespace my_namespace
    {
        MyPlugin::MyPlugin()
            : base_class_namespace::PluginBaseClass()
        ...
    }
    
    PLUGINLIB_EXPORT_CLASS(my_namespace::MyPlugin, base_class_namespace::PluginBaseClass)