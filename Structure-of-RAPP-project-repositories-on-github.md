[Home](https://github.com/rapp-project/rapp-robot-nao/wiki) | [Previous](https://github.com/rapp-project/rapp-robot-nao/wiki/General-structure-of-RAPP-system) | [Next](https://github.com/rapp-project/rapp-robot-nao/wiki/Structure-of-virtual-machine)

-----

## [rapp-robot-nao](https://github.com/rapp-project/rapp-robot-nao/tree/master)

   * rapp_api - packge that encapsulates rapp_ros_naoqi_wrappings services into functions. Creates libraries containing RAPP functions.
   * rapp_core_agent - package that contains core agent control subsystem
   * rapp_ros_naoqi_wrappings - package that wrapps naoqi libraries and delivers services to rapp_api
   * scripts - scripts that are invoked on Nao, VM and RappStore

## [rapp_applications/nao](https://github.com/rapp-project/rapp-applications/tree/master/nao)
   * data - folder with data needed for dynamic agents (e.g. recorded file sound, etc)
   * hz_packages:
      * hz - folder where hz packages will be created
      * template_package - template files needed to create hz package. It contains run script, which will be invoked by core agent after downloading dynamic agent.
      * store_interaction.js - file needed by Nao robot to connect with the Rapp store
   * scripts - scripts needed to generate hz packages
   * src - dynamic agent packages

-----
[Home](https://github.com/rapp-project/rapp-robot-nao/wiki) | [Previous](https://github.com/rapp-project/rapp-robot-nao/wiki/General-structure-of-RAPP-system) | [Next](https://github.com/rapp-project/rapp-robot-nao/wiki/Structure-of-virtual-machine)