## Preparation on virtual machine
Run script <b>send_packages_nao.sh</b> to send libraries to Nao robot. Script uses ```rsync``` mechanism. It creates on NAo the following structure:
   * ws_ros/install_isolated - ROS core installed
   * ws_ros_additional_packages/install_isolated - ROS dependent/independent packages and labraries installed
   * scripts - scripts for Nao

Additionally script archive scripts that are needed on Nao robot and data needed e.g for connecting with Rapp Store:
   * nao_scripts - is copied into /home/nao/scripts/ folder
   * data - is copied into /home/nao/ws_rapp_applications_nao/nao/ folder

Script sends all archived files to NAO robot with a given ip address. Files will be copied to /home/nao/ folder.
   * usage: <b>bash send_packages_nao.sh NAO_IP_ADDRESS</b>
      * NAO_IP_ADDRESS - ip address of Nao robot

```
# Invoke on VM
bash /home/nao/scripts/vm_send_packages_nao.sh <NAO_IP_ADDRESS>
```
Note that if you can't find the above mentioned script then you probably didn't "execute" vm_preparation_to_build_packages.sh script. Go back then to <a href="https://github.com/rapp-project/rapp-robot-nao/wiki/Installation-of-necessary-packages">Installation of necessary packages</a> tutorial.

## Update of NAO file structure
If source code on github was changed, your virtual machine and Nao robot need update of file structure, call just the following script ```vm_update_structure.sh```. It downloads source code from github, compiles rapp packages and synchronizes files between virtual machine and Nao robot. Nao robot will be now ready for work. Invoke the following script:
```
bash /home/nao/script/vm_update_structure.sh <NAO_IP_ADDRESS>
```