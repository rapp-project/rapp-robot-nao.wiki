[Home](https://github.com/rapp-project/rapp-robot-nao/wiki) | [Previous](https://github.com/rapp-project/rapp-robot-nao/wiki/Structure-of-virtual-machine) | [Next](https://github.com/rapp-project/rapp-robot-nao/wiki/Installation-of-necessary-packages)

-----

Before you start working on RAPP system you need to download Oracle VM Virtual Box and then download virtual machine opennao-vm-2.1.2.17. It will be used to compile packages for NAO robot. 

## Download Oracle VM Virtual Box
Oracle VM Virtual Box allows to run multiple and different operating systems on the same computer at the same time. In our case we will need to run gentoo operating system.
<a href="http://www.oracle.com/technetwork/server-storage/virtualbox/downloads/index.html">Download</a> the latest version of Oracle VM Virtual Box for Ubuntu.

## Download virtual machine
<!--There are two virtual machines:-->
Currently there is only one image available:
   * Clean virtual machine with ros source files ready to compile and three scripts that set whole rapp structure on virtual machine, download actual github source codes and compile them <a href="https://www.dropbox.com/s/zy0yr0wzt7z91pp/opennao-vm-2.1.2.18_clean.ova?dl=0">download</a> - (RECOMMENDED)

<!-- * Ready virtual machine - You get an image of virtual machine with ROS installed with other required libraries. You get a correct file structure of virtual machine. If you want to test helloworld or voicemail dynamic agent tasks then generate hz packages and prepare you Nao robot. You also can write your dynamic agent task and compile/build it and generate hz package. <a href="https://www.dropbox.com/s/kpzlx8qurok6qnq/vm_nao_ros_ready_v1.9.ova?dl=0">Download</a> an image of vm_nao_ros_ready_v1.7.ova -->

## Import of image in Oracle VM Virtual Box
The image files is stored in ova file. To import it please open the Oracle VM Virtual Box and select:



File -> Import Appliance -> Choose downloaded file -> Next -> Import

-----
[Home](https://github.com/rapp-project/rapp-robot-nao/wiki) | [Previous](https://github.com/rapp-project/rapp-robot-nao/wiki/Structure-of-virtual-machine) | [Next](https://github.com/rapp-project/rapp-robot-nao/wiki/Installation-of-necessary-packages)