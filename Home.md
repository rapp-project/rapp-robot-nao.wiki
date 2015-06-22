# General structure of RAPP system
Figure 1 presents the general structure of the RAPP system, consisting of agents residing in the cloud and a robot.
The cloud part of the system contains a repository agent `a_rep` and a cloud agent `a_core`
The former holds the RApp store, enables the robots to download RAPP applications (RApps in short) delivered by the RApp providers and, additionally, may offer certain computational services.
The `a_cloud` represents one or more agents that might be activated by `a_rep` or are simply external service providers, such as external databases, email servers etc. -- because of this there is a striped background behind `a_cloud`.
Each robot contains a specific core agent `a_core`, which governs both its effectors and receptors, thus exposing the robot hardware through an appropriate representation to the RApps. The core agent `a_core` communicates with `a_rep`, thus it is able to download RApps.
RApps are composed of a single dynamic agent `a_dyn` executed on a robot and might be supplemented with agents running in the cloud.
When `a_dyn` is executed `a_core` becomes passive, whereas `a_dyn` supervises the robot using its predefined services offered by `a_core`.

![Figure 1: aaa](https://github.com/rapp-project/rapp-robot-nao/blob/wiki_images/rapp_structure.png)

More information of the general structure of RAPP system can be [found in here...](https://github.com/rapp-project/rapp-robot-nao/wiki/General-structure-of-RAPP-system)




# Preparation of virtual machine for RAPP development
_Required system on virtual machine: Gentoo (the same as on Nao robot!)_

The virtual machine is required for development, compilation and installation of Core and Dynamic Agents for Nao robot.
For this reason it depends on many different libraries and tools.
   * [Structure of virtual machine](https://github.com/rapp-project/rapp-robot-nao/wiki/Structure-of-virtual-machine) - describes the general structure  of directories and dependencies of Virtual Maching

   * [Installation of virtual machine](https://github.com/rapp-project/rapp-robot-nao/wiki/Installation-of-virtual-machine) - contains instructions regarding installation of Oracle VM Virtual Box along with image of OpenNAO Virtual Machine

   * [Installation of necessary packages](https://github.com/rapp-project/rapp-robot-nao/wiki/Installation-of-necessary-packages) - explains how to download, compile and install required ROS packages and libraries

# Working on virtual machine
   * [Download and compilation of dynamic and core agent](https://github.com/rapp-project/rapp-robot-nao/wiki/Download-and-compilation-of-dynamic-and-core-agent)
   * [Creating the hz package](https://github.com/rapp-project/rapp-robot-nao/wiki/Creating-the-hz-package)

# Preparation of NAO robot
Required system on Nao robot: Aldebaran RT (based on Gentoo)
   * [Folder structure of Nao robot] (https://github.com/rapp-project/rapp-robot-nao/wiki/Folder-structure-of-Nao-robot)
   * [Configuration and copying libraries on NAO robot](https://github.com/rapp-project/rapp-robot-nao/wiki/Configuration-and-copying-libraries-on-NAO-robot)
   * [Running ROS and HOP on NAO](https://github.com/rapp-project/rapp-robot-nao/wiki/Running-ROS-and-HOP-on-NAO)
   * [Preparation of core agent](https://github.com/rapp-project/rapp-robot-nao/wiki/Preparation-of-core-agent)
   * [Running core agent](https://github.com/rapp-project/rapp-robot-nao/wiki/Running-core-agent)

# Running dynamic agent
  * [Running dynamic agent](https://github.com/rapp-project/rapp-robot-nao/wiki/Running-dynamic-agent)

# Writting dynamic agent (virtual machine)
   * [Structure of RAPP project repository on github](https://github.com/rapp-project/rapp-robot-nao/wiki/Structure-of-RAPP-project-repository-on-github)
   * [Implementation of dynamic agent](https://github.com/rapp-project/rapp-robot-nao/wiki/Implementation-of-dynamic-agent)
   * [Rapp API functions](https://github.com/rapp-project/rapp-robot-nao/wiki/Rapp-API-functions)
   * [Adding new task to NAO commands](https://github.com/rapp-project/rapp-robot-nao/wiki/Adding-new-task-to-NAO-commands)

If dynamic agent was written then it should be compiled and archived as a hz package in repository. Follow tutorials described in section <b>Working on virtual machine</b>

# Preparation of PC to work as a repository
_Required system: Ubuntu 14.04_
   * [Preparation of repository agent](https://github.com/rapp-project/rapp-robot-nao/wiki/Preparation-of-repository-agent)
   * [Running and configuration of repository agent](https://github.com/rapp-project/rapp-robot-nao/wiki/Running-and-configuration-of-repository-agent)


