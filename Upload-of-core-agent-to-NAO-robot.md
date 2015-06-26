[Home](https://github.com/rapp-project/rapp-robot-nao/wiki) | [Previous](https://github.com/rapp-project/rapp-robot-nao/wiki/Download-and-compilation-of-core-agent) | [Next](https://github.com/rapp-project/rapp-robot-nao/wiki/Running-core-agent)

-----

## Send installed core agent packages
Run script <b>vm_send_core_agent_packages_to_nao.sh</b> to send installed core agent packages to Nao robot. Script uses ```rsync``` mechanism. It creates on NAo the following structure:
   * ws_rapp_nao/install_isolated - core agent packages
   * ws_rapp_applications_nao/

Script sends installed core agent packages to NAO robot with a given NAO ip address. Files will be copied to /home/nao/ folder.
   * usage: <b>bash vm_send_core_agent_packages_to_nao.sh NAO_IP_ADDRESS</b>
      * NAO_IP_ADDRESS - ip address of Nao robot

```
# Invoke on VM
vm_send_core_agent_packages_to_nao.sh <NAO_IP_ADDRESS>
```

-----
[Home](https://github.com/rapp-project/rapp-robot-nao/wiki) | [Previous](https://github.com/rapp-project/rapp-robot-nao/wiki/Download-and-compilation-of-core-agent) | [Next](https://github.com/rapp-project/rapp-robot-nao/wiki/Running-core-agent)