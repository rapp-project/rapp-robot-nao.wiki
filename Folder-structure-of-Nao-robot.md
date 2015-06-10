Base: [Nao Tutorials](https://github.com/rapp-project/rapp-robot-nao/wiki/Nao-Tutorials)
Prev: [Creating the hz package](https://github.com/rapp-project/rapp-robot-nao/wiki/Creating-the-hz-package)
Next: [Configuration and copying libraries on NAO robot](https://github.com/rapp-project/rapp-robot-nao/wiki/Configuration-and-copying-libraries-on-NAO-robot)

# Folder structure of Nao robot
Nao robot ready to work should contain:
## Four workspaces 
   * ws_ros
   * ws_ros_additional_packages
   * ws_rapp_nao
   * ws_rapp_applications
   * ws_rapp_applications_nao

### ws_ros
Workspace with compiled ROS core packages. In <b>~ws_ros/install_isolated</b> you can find compiled ROS core packages.

### ws_ros_additional_packages
Workspace with compiled additional ROS packages and external libraries. You can find compiled additional ROS packages in <b>~/ws_ros_additional_packages/install_isolated</b> folder.

### ws_rapp_nao
Workspace with compiled core agent packages downloaded from github repository <a href="https://github.com/rapp-project/rapp-robot-nao">rapp-robot-nao</a>. You can find compiled core agent packages in <b>~/ws_rapp_nao/install_isolated</b> folder.

### ws_rapp_applications
Folder with data needed for dynamic agents (e.g. recorded file sound, etc)

### ws_rapp_applications_nao
Workspace where downloaded hz packages will be extracted. Compiled dynamic agent packages will be held in <b>~/ws_rapp_applications_nao/install_isolated</b> folder.