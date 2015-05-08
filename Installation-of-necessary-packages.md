Base: [Nao tutorials](https://github.com/rapp-project/rapp-robot-nao/wiki/Nao-Tutorials)
Prev: [Structure of virtual machine](https://github.com/rapp-project/rapp-robot-nao/wiki/Structure-of-virtual-machine)
Next: * [Download and compilation of dynamic and core agent](https://github.com/rapp-project/rapp-robot-nao/wiki/Download-and-compilation-of-dynamic-and-core-agent)

# Installation of necessary packages

## Installation of ROS indigo on VM
Before installation of ROS Indigo onto NAO robot it is needed to download and compile source codes on virtual machine. Then compiled files are copied from virtual machine to NAO robot. Follow two sections [1-2] from a given <a href="http://wiki.ros.org/nao/Tutorials/Installation/compileFromVirtualNao">tutorial</a>.

In the above tutorial you should have created my_workspace workspace. There will be held the whole ROS structure and the other necessary compiled files.
 
## Installation of additional packages/programs
The following packages/programs are needed to be downloaded and installed:
   <!--* hop (hop-3.0.0-pre14.tar.gz)-->
   <!--* bigloo (bigloo4.2a-alpha22Apr15.tar.gz)-->
   * vmime
   * gsasl
   * yaml-cpp
   * image_common
   * nodelet_core
   * bond_core
   * cmake_modules
   * vision_opencv
   * rosbridge_suite

## If you downloaded vm that is ready to work
Go to the [next tutorial](https://github.com/rapp-project/rapp-robot-nao/wiki/Download-and-compilation-of-dynamic-and-core-agent)

## Else use the following scripts to prepare VM
To get a virtual machine ready to work just from clean virtual machine (described tutorial before) do the following steps:

### Run script to generate rapp structure
You will be asked to enter your github login and password in order to clone two rapp repositories: rapp-applications and rapp-robot-nao.
```
bash ~/scripts/vm_preparation_to_build_packages.sh 1
```

Here you can find the above described <a href="https://github.com/rapp-project/rapp-robot-nao/blob/master/scripts/vm_scripts/vm_preparation_to_build_packages.sh">script</a>

### Run script to download and compile additional ROS packages and external libraries
```
bash ~/scripts/vm_compile_additional_packages.sh
```

Here you can find the above described <a href="https://github.com/rapp-project/rapp-robot-nao/blob/master/scripts/vm_scripts/vm_compile_additional_packages.sh">script</a>