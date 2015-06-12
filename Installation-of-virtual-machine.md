Base: [Nao tutorials](https://github.com/rapp-project/rapp-robot-nao/wiki/Nao-Tutorials)
Prev: [Running and configuration of repository agent](https://github.com/rapp-project/rapp-robot-nao/wiki/Running-and-configuration-of-repository-agent)
Next: [Structure of virtual machine](https://github.com/rapp-project/rapp-robot-nao/wiki/Structure-of-virtual-machine)

# Installation of virtual machine

Before you start working on RAPP system you need to download Oracle VM Virtual Box and then download virtual machine opennao-vm-2.1.0.19. It will be used to compile packages for NAO robot. 

## Download Oracle VM Virtual Box
Oracle VM Virtual Box allows to run multiple and different operating systems on the same computer at the same time. In our case we will need to run gentoo operating system.
<a href="http://www.oracle.com/technetwork/server-storage/virtualbox/downloads/index.html">Download</a> the latest version of Oracle VM Virtual Box for Ubuntu.

## Download virtual machine
There are two virtual machines:
   * Clean virtual machine with ros source files ready to compile and three scripts that set whole rapp structure on virtual machine, download actual github source codes and compile them <a href="https://www.dropbox.com/s/qeb6klw9sjmzj2y/vm_nao_ros_clean_v1.5.ova?dl=0">download</a> - (RECOMMENDED)
   * Ready virtual machine - (NOT yet RECOMMENDED - because structure is not final) - You get an image of virtual machine with ROS installed with other required libraries. You get a correct file structure of virtual machine. If you want to test helloworld or voicemail dynamic agent tasks then generate hz packages and prepare you Nao robot. You also can write your dynamic agent task and compile/build it and generate hz package. <a href="https://www.dropbox.com/s/2c0wtkw0t1jgtgh/vm_nao_ros_ready_v1.6.ova?dl=0">Download</a> an image of vm_nao_ros_ready_v1.6.ova


## Import ova file into Oracle VM Virtual Box
Open Oracle VM Virtual Box. Select File -> Import Appliance -> Choose downloaded file -> Next -> Import