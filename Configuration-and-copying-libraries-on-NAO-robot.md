Base: [Nao tutorials](https://github.com/rapp-project/rapp-robot-nao/wiki/Nao-Tutorials)
Prev: [Folder structure of Nao robot] (https://github.com/rapp-project/rapp-robot-nao/wiki/Folder-structure-of-Nao-robot)
Next: [Running ROS and HOP on NAO](https://github.com/rapp-project/rapp-robot-nao/wiki/Running-ROS-and-HOP-on-NAO)

# Configuration and copying libraries on NAO robot

## Preparation on virtual machine
Run script <b>send_packages_nao.sh</b> to archive workspaces, send them to Nao robot, extract on Nao and prepare the needed file structure:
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
bash /home/nao/ws_rapp_nao/src/rapp-robot-nao/scripts/vm_scripts/vm_send_packages_nao.sh <NAO_IP_ADDRESS>
```


## Preparation on NAO
As the first step extract scripts that were send onto NAO. 

```
# Invoke on NAO
cd /home/scripts/
tar xf ../nao_scripts.tar.gz
```

Next you should create needed workspaces, extract downloaded files and remove archived files. Invoke a <a href="https://github.com/rapp-project/rapp-robot-nao/blob/master/scripts/nao_scripts/nao_extract_workspaces.sh">script</a>. 
```
# Invoke on NAO
bash /home/nao/scripts/nao_scripts/nao_extract_workspaces.sh
```

On Nao robot you also need to download and install hop and bigloo. Invoke a <a href="https://github.com/rapp-project/rapp-robot-nao/blob/master/scripts/nao_scripts/nao_install_hop.sh">script</a>.
```
# Invoke on NAO
bash /home/nao/scripts/nao_scripts/nao_install_hop.sh
```