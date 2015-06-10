Base: [Nao tutorials](https://github.com/rapp-project/rapp-robot-nao/wiki/Nao-Tutorials)
Prev: [Installation of necessary packages](https://github.com/rapp-project/rapp-robot-nao/wiki/Installation-of-necessary-packages)
Next: [Creating the hz package](https://github.com/rapp-project/rapp-robot-nao/wiki/Creating-the-hz-package)

# Download and compilation of dynamic and core agent
## Download dynamic and core agent
To create correct vm structure and download dynamic and core agents invoke the following script (if you have done a previous tutorial <a href="https://github.com/rapp-project/rapp-robot-nao/wiki/Installation-of-necessary-packages">Installation of necessary packages</a> skip this and go to "Compilation of dynamic and core agent"):
```
bash ~/scripts/vm_preparation_to_build_packages.sh 1
```

Script used above is the same as <a href="https://github.com/rapp-project/rapp-robot-nao/blob/master/scripts/vm_scripts/vm_preparation_to_build_packages.sh">script</a>

## Compilation of dynamic and core agent
To ws_rapp_nao and ws_rapp_applications_nao workspaces invoke the following script:
```
bash ~/scripts/vm_compile_rapp_workspaces.sh
```

Script used above is the same as <a href="https://github.com/rapp-project/rapp-robot-nao/blob/master/scripts/vm_scripts/vm_compile_rapp_workspaces.sh">script</a>