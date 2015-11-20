Welcome to the vigir_pluginlib wiki!

Notes:
# How to add new plugins:
1. Export plugin:
`#include <pluginlib/class_list_macros.h>

namespace my_namespace
{
MyPlguin::MyPlugin()
    
}

PLUGINLIB_EXPORT_CLASS(vigir_footstep_planning::ConstStepCostEstimator, vigir_footstep_planning::StepCostEstimatorPlugin)`