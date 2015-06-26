[Home](https://github.com/rapp-project/rapp-robot-nao/wiki) | [Previous] (https://github.com/rapp-project/rapp-robot-nao/wiki/Structure-of-directories-on-Nao-robot) | [Next](https://github.com/rapp-project/rapp-robot-nao/wiki/Download-and-compilation-of-core-agent)

-----

## Send installed ros-dependent and ros-independent libraries
Run script <b>vm_send_ros_libraries_to_nao.sh</b> to send libraries to Nao robot. Script uses ```rsync``` mechanism. It creates on NAo the following structure:
   * ws_ros/install_isolated - ROS core installed
   * ws_ros_additional_packages/install_isolated - ROS dependent/independent packages and labraries installed
   * scripts - scripts for Nao

Script sends all archived files to NAO robot with a given ip address. Files will be copied to /home/nao/ folder.
   * usage: <b>bash vm_send_ros_libraries_to_nao.sh NAO_IP_ADDRESS</b>
      * NAO_IP_ADDRESS - ip address of Nao robot

```
# Invoke on VM
vm_send_ros_libraries_to_nao.sh <NAO_IP_ADDRESS>
```

-----
[Home](https://github.com/rapp-project/rapp-robot-nao/wiki) | [Previous] (https://github.com/rapp-project/rapp-robot-nao/wiki/Structure-of-directories-on-Nao-robot) | [Next](https://github.com/rapp-project/rapp-robot-nao/wiki/Download-and-compilation-of-core-agent)