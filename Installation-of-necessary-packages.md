# Installation of necessary packages

## How to log into Nao virtual machine
After running the Oracle VM Virtual Box you must activate the OpenNAO Virtual Machine and login on the basic nao account:
```
login: nao
password: nao
```

## Installation of additional packages/programs
Aside of ROS Indigo, there are several packages that need to be downloaded and installed on Virtual Machine.
ROS-independent software packages:
   * vmime
   * gsasl
   * yaml-cpp
   * openssl
   * bigloo
   * hop

ROS-dependent software packages:
   * nodelet_core
   * bond_core
   * cmake_modules
   * image_common
   * vision_opencv
   * rosbridge_suite

<!--## If you downloaded vm that is ready to work...
If you download - "Ready virtual machine" you can skip the following tutorial and go to the next. But it is better (just in case) to update repositories from github (go to "Call script to generate rapp structure") 

## ... Otherwise use the following scripts to prepare VM-->
To get a virtual machine ready to work from clean virtual machine (described tutorial before) do the following steps:

### Call script to generate rapp structure
Script downloads actual version of github repositories. You will be asked to enter your github login and password in order to clone two rapp repositories: rapp-applications and rapp-robot-nao.

Remember to connect your virtual machine to the internet before you "execute" the following script.
```
vm_preparation_to_build_packages.sh
```

Here you can find the above described <a href="https://github.com/rapp-project/rapp-robot-nao/blob/master/scripts/vm_scripts/vm_preparation_to_build_packages.sh">script</a>

### Call script to download and compile additional ROS packages and external libraries

Script builds packages from ws_ros workspace (if not compiled). Downloads external libraries (gsasl, vmime, hop, bigloo, openssl), needed ROS packages (bond_core, cmake_modules, image_common, nodelet_core, vision_opencv, rosbridge_suite) and installs/builds them into /home/nao/ws_ros_additional_packages/install_isolated/
```
vm_compile_additional_packages.sh
```



Here you can find the above described <a href="https://github.com/rapp-project/rapp-robot-nao/blob/master/scripts/vm_scripts/vm_compile_additional_packages.sh">script</a>