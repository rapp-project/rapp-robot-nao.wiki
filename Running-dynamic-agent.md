Base: [Nao tutorials](https://github.com/rapp-project/rapp-robot-nao/wiki/Nao-Tutorials)
Prev: [Running core agent](https://github.com/rapp-project/rapp-robot-nao/wiki/Running-core-agent)
Next: [Structure of RAPP project repository on github](https://github.com/rapp-project/rapp-robot-nao/wiki/Structure-of-RAPP-project-repository-on-github)

# Running dynamic agent
It is necessary to launch all nodes given in a previous [tutorial](https://github.com/rapp-project/rapp-robot-nao/wiki/Running-core-agent).
Dynamic agent is launched when user says a command (name of a package from RAPP Store). If a command was not recognized then user is asked to repeat it. 

## List of commands accepted by core agent
   * hello - downloading helloworld-1.0.0.hz package from RAPP Store and launching a helloworld - dynamic agent package
   * email - downloading voicemail-1.0.0.hz package from RAPP Store and launching a voicemail - dynamic agent package