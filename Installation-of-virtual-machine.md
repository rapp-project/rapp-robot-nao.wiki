Base: [[RAPPNaoTutorials][Nao Tutorials]]
Prev: [[RAPPRepositoryAgentRunning][Running and configuring repository agent]]
Next: [[RAPPVirtualMachineStructure][Structure of necessary virtual machine]]

# Header 1 Installation of virtual machine

Before you start working on RAPP system you need to download Oracle VM Virtual Box and then download virtual machine opennao-vm-2.1.0.19. It will be used to compile packages for NAO robot. 

## Header 2 Download Oracle VM Virtual Box
Oracle VM Virtual Box allows to run multiple and different operating systems on the same computer at the same time. In our case we will need to run gentoo operating system.
<a href="http://www.oracle.com/technetwork/server-storage/virtualbox/downloads/index.html">Download</a> the latest version of Oracle VM Virtual Box for Ubuntu.

## Header 2 Download virtual machine
There are two virtual machines:
   * Clean virtual machine with ros source files ready to compile and three scripts that set whole rapp structure on virtual machine, download actual github source codes and compile them <a href="https://www.dropbox.com/s/xt7pn4d8hmxswlx/vm_nao_ros_clean_v1.2.ova?dl=0">download</a>.
   * Ready virtual machine - now you can copy correct workspaces on Nao robot and generate hz packages <a href="https://www.dropbox.com/s/z0olik0nfcr03qf/vm_nao_ros_v1.4.ova?dl=0">download</a>.


## Header 2 Import ova file into Oracle VM Virtual Box
Open Oracle VM Virtual Box. Select File -> Import Appliance -> Choose downloaded file -> Next -> Import