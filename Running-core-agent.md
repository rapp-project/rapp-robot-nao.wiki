Base: [Nao tutorials](https://github.com/rapp-project/rapp-robot-nao/wiki/Nao-Tutorials)
Prev: [Preparation of core agent](https://github.com/rapp-project/rapp-robot-nao/wiki/Preparation-of-core-agent)
Next: [Running dynamic agent](https://github.com/rapp-project/rapp-robot-nao/wiki/Running-dynamic-agent)

# Running core agent
## Running rapp_ros_naoqi_wrappings
Launches launch file from rapp_robot_agent package which delivers ROS services needed to control Nao robot.
```
bash /home/nao/ws_rapp_nao/src/rapp-robot-nao/scripts/nao_scripts/nao_launch_wrappings_node.sh
```

## Running rapp_core_agent
Launches launch file from rapp package which controls the whole Nao robot. It also asks user for a name of package which will be downloaded from RAPP Store and launched.
```
bash /home/nao/ws_rapp_nao/src/rapp-robot-nao/scripts/nao_scripts/nao_launch_core_agent_node.sh
```