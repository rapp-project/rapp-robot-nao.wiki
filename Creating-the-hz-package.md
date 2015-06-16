Base: [Nao tutorials](https://github.com/rapp-project/rapp-robot-nao/wiki/Nao-Tutorials)
Prev: [Download and compilation of dynamic and core agent](https://github.com/rapp-project/rapp-robot-nao/wiki/Download-and-compilation-of-dynamic-and-core-agent)
Next: [Folder structure of Nao robot] (https://github.com/rapp-project/rapp-robot-nao/wiki/Folder-structure-of-Nao-robot)

# Creating the hz package
If you have done a previous [tutorial](https://github.com/rapp-project/rapp-robot-nao/wiki/Download-and-compilation-of-dynamic-and-core-agent) then your dynamic agent package was downloaded and built. The file structure is in the correct order. Now you are ready to generate automatically - RApps - Rapp Applications.
 
## Remember to edit script
Edit script <a href="https://github.com/rapp-project/rapp-applications/blob/master/nao/hz_packages/template_package/run">/home/nao/ws_rapp_applications/rapp-applications/nao/hz_packages/template_package/run</a> which will be invoked by core agent - control subsystem - rapp_core_agent package. Edit PACKAGE_NAME in line number 7, give the name of dynamic package. Generator will create hz package with the name as follows: PACKAGE_NAME-1.0.0.hz.

You can also add other commands into run script. But remember to keep the given structure.

```
nano /home/nao/ws_rapp_applications/rapp-applications/nao/hz_packages/template_package/run
```
then modify PACKAGE_NAME constant to <name of your dynamic package>, e.g: PACKAGE_NAME="helloworld" or PACKAGE_NAME="voicemail"

## Generating Rapp Application from vm
Invoke script that will generate hz package:
   * usage: <b>bash ~/scripts/rapp_create_hz.sh PACKAGE_NAME FLAG</b>
      * PACKAGE_NAME  - package name
      * FLAG
         * 0 - to generate hz without building ws_rapp_applications_nao workspace
         * 1 - building ws_rapp_applications_nao workspace

To compile ws_rapp_applications_nao workspace and then generate package (e.g. helloworld-1.0.0.hz from helloworld package) type:
```
bash ~/ws_rapp_applications/rapp-applications/nao/scripts/rapp_create_hz.sh helloworld 1
```

To generate package (e.g. voicemail-1.0.0.hz from voicemail package) without building again ws_rapp_applications_nao workspace type:
```
bash ~/ws_rapp_applications/rapp-applications/nao/scripts/rapp_create_hz.sh voicemail 0
```

You will find hz files (RApps) in the following folder:
```
cd ~/ws_rapp_applications/rapp-applications/nao/hz_packages/hz
ls
# You will get:
# helloworld-1.0.0.hz  voicemail-1.0.0.hz
```

## Copy hz package to Rapp Store
Now you are ready to copy generated hz package to Rapp Store, e.g helloworld-1.0.0.hz:
```
scp /home/nao/ws_rapp_applications/rapp-applications/nao/hz_packages/hz/helloworld-1.0.0.hz <RAPP_STORE_NAME>@<IP_ADDRESS>:<PATH>
```

If you can't copy a package from your virtual machine to your machine that launches virtual machine then type:
```
cd <YOUR_HZ_RAPP_STORE_PATH>
scp nao@<YOUR_VM_IP_ADDRESS>:/home/nao/ws_rapp_applications/rapp-applications/nao/hz_packages/hz/helloworld-1.0.0.hz .
```

In folder ~/ws_rapp_applications/rapp-applications/nao/hz_packages/packages you can find dynamic agent packages ready to be archived in form of hz packages. <b>If you forgot</b> to edit run file, modify run script that is in the folder associated with your dynamic agent package. To archive it as hz package type manually:
```
tar czvf <name_of_your_package>-1.0.0.hz /home/nao/ws_rapp_applications/rapp-applications/nao/hz_packages/packages/<name_of_your_package>
```

## Remotely generating hz package using virtual machine 
Modify in script rappstore_generate_and_get_hz.sh value of PATH_TO_SCRIPTS. Script requires four parameters:
   * usage: <b>bash rappstore_generate_and_get_hz.sh VM_IP_ADDRESS PACKAGE_NAME FLAG1 FLAG2</b>
      * VM_IP_ADDRESS
      * PACKAGE_NAME
      * FLAG1
         * 0 - without downloading repository from github
         * 1 - downloading repository from github
      * FLAG2
         * 0 - without compilation
         * 1 - with compilation

The following script remotely generates voicemail-1.0.0.hz and copies it into the rappstore machine:
```
bash ~/path_to_rappstore_scripts/rappstore_generate_and_get_hz.sh 192.168.1.5 voicemail 0 0
ls
# You will get:
# helloworld-1.0.0.hz  voicemail-1.0.0.hz
```
 