Base: [Nao tutorials](https://github.com/rapp-project/rapp-robot-nao/wiki/Nao-Tutorials)
Prev: [Structure of virtual machine](https://github.com/rapp-project/rapp-robot-nao/wiki/Structure-of-virtual-machine)
Next: [Download and compilation of dynamic and core agent](https://github.com/rapp-project/rapp-robot-nao/wiki/Download-and-compilation-of-dynamic-and-core-agent)

# Installation of necessary packages

## How to log into Nao virtual machine
```
login: nao
password: nao
```

## Installation of ROS indigo on VM
Before installation of ROS Indigo onto NAO robot it is needed to download and compile source codes on virtual machine. Then compiled files are copied from virtual machine to NAO robot. Given (<a href="https://github.com/rapp-project/rapp-robot-nao/wiki/Installation-of-virtual-machine">VM images</a>) contain source files of ROS core packages/dependencies from a given <a href="http://wiki.ros.org/nao/Tutorials/Installation/compileFromVirtualNao">tutorial</a>.
 
## Installation of additional packages/programs
The following packages/programs are needed to be downloaded and installed:
   * vmime
   * gsasl
   * yaml-cpp
   * image_common
   * nodelet_core
   * bond_core
   * cmake_modules
   * vision_opencv
   * rosbridge_suite
   * openssl
   * bigloo
   * hop

## If you downloaded vm that is ready to work
If you download - "Ready virtual machine" you can skip the following tutorial and go to the next. But it is better (just in case) to update repositories from github (go to "Call script to generate rapp structure") 

## Else use the following scripts to prepare VM
To get a virtual machine ready to work just from clean virtual machine (described tutorial before) do the following steps:

### Call script to generate rapp structure
Script downloads actual version of github repositories. You will be asked to enter your github login and password in order to clone two rapp repositories: rapp-applications and rapp-robot-nao.

Remember to connect your virtual machine to the internet before you "execute" the following script.
```
bash ~/scripts/vm_preparation_to_build_packages.sh 1
```

Here you can find the above described <a href="https://github.com/rapp-project/rapp-robot-nao/blob/master/scripts/vm_scripts/vm_preparation_to_build_packages.sh">script</a>

### Call script to download and compile additional ROS packages and external libraries

Script builds packages from ws_ros workspace (if not compiled). Downloads external libraries (gsasl, vmime, hop, bigloo, openssl), needed ROS packages (bond_core, cmake_modules, image_common, nodelet_core, vision_opencv, rosbridge_suite) and installs/builds them into /home/nao/ws_ros_additional_packages/install_isolated/
```
bash ~/scripts/vm_compile_additional_packages.sh
```



Here you can find the above described <a href="https://github.com/rapp-project/rapp-robot-nao/blob/master/scripts/vm_scripts/vm_compile_additional_packages.sh">script</a>