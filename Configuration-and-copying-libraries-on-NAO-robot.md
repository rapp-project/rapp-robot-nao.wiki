Base: [Nao tutorials](https://github.com/rapp-project/rapp-robot-nao/wiki/Nao-Tutorials)
Prev: [Folder structure of Nao robot] (https://github.com/rapp-project/rapp-robot-nao/wiki/Folder-structure-of-Nao-robot)
Next: [Running ROS and HOP on NAO](https://github.com/rapp-project/rapp-robot-nao/wiki/Running-ROS-and-HOP-on-NAO)

# Configuration and copying libraries on NAO robot

## Preparation on virtual machine
Run script <b>send_packages_nao.sh</b> to archive workspaces:
   * ws_ros
   * ws_ros_additional_packages
   * ws_rapp_nao 
Additionally script archive scripts that are needed on Nao robot:
   * nao_scripts
Script sends all archived files to NAO robot with a given ip address. Files will be copied to /home/nao/ folder.
   * usage: <b>bash send_packages_nao.sh NAO_IP_ADDRESS</b>
      * NAO_IP_ADDRESS - ip address of Nao robot

```
# Invoke on VM
bash /home/nao/ws_rapp_nao/src/rapp-robot-nao/scripts/vm_scripts/send_packages_nao.sh <NAO_IP_ADDRESS>
```


## Preparation on NAO
Download and install hop and bigloo. Invoke a <a href="https://github.com/rapp-project/rapp-robot-nao/blob/master/scripts/nao_scripts/nao_install_hop.sh">script</a>.
```
# Invoke on NAO
bash /path_to_script/nao_install_hop.sh
```

Create the needed workspaces, extract downloaded files and remove archived files. Invoke a <a href="https://github.com/rapp-project/rapp-robot-nao/blob/master/scripts/nao_scripts/nao_extract_workspaces.sh">script</a>. 
```
# Invoke on NAO
bash /path_to_script/nao_extract_workspaces.sh
```
