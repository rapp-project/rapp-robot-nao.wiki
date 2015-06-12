Base: [Nao tutorials](https://github.com/rapp-project/rapp-robot-nao/wiki/Nao-Tutorials)
Prev: [Folder structure of Nao robot] (https://github.com/rapp-project/rapp-robot-nao/wiki/Folder-structure-of-Nao-robot)
Next: [Running ROS and HOP on NAO](https://github.com/rapp-project/rapp-robot-nao/wiki/Running-ROS-and-HOP-on-NAO)

# Configuration and copying libraries on NAO robot

## Preparation on virtual machine
Run script <b>send_packages_nao.sh</b> to archive workspaces, send them to Nao robot, extract on Nao and prepare the needed file structure:
   * ws_ros
   * ws_ros_additional_packages
   * ws_rapp_nao 

Additionally script archive scripts that are needed on Nao robot and data needed e.g for connecting with Rapp Store:
   * nao_scripts - is copied into /home/nao/scripts/ folder
   * data - is copied into /home/nao/ws_rapp_applications_nao/nao/ folder

Script sends all archived files to NAO robot with a given ip address. Files will be copied to /home/nao/ folder. It also remotely installs hop and bigloo on NAO in /home/nao/programs folder.
   * usage: <b>bash send_packages_nao.sh NAO_IP_ADDRESS</b>
      * NAO_IP_ADDRESS - ip address of Nao robot

```
# Invoke on VM
bash /home/nao/scripts/vm_send_packages_nao.sh <NAO_IP_ADDRESS>
```
Note that if you can't find the above mentioned script then you probably didn't "execute" vm_preparation_to_build_packages.sh script. Go back then to <a href="https://github.com/rapp-project/rapp-robot-nao/wiki/Installation-of-necessary-packages">Installation of necessary packages</a> tutorial.