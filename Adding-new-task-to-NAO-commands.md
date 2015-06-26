-----

[Home](https://github.com/rapp-project/rapp-robot-nao/wiki) | [Previous](https://github.com/rapp-project/rapp-robot-nao/wiki/sending-hz-to-repository)

-----

The main task of <a href="https://github.com/rapp-project/rapp-robot-nao/tree/master/rapp_core_agent">rapp_core_agent</a> package is:
   * control the Nao robot
   * obtain the information from user which application should be downloaded 
   * download, install and execute given RApp from repository


## Edit config file in rapp_core_agent
If you want to add a new task to Rapp Store, e.g test then you should modify <a href="https://github.com/rapp-project/rapp-robot-nao/blob/master/rapp_core_agent/cfg/applications.yaml">configuration file</a>. It is a yaml file which contain the list of hz packages associated with a words to be recognizes by NAO robot.

### Add new command to a configuration file
Being on NAO loged in, go to the rapp_core_agent shared files:
```
cd /home/nao/ws_rapp_nao/install_isolated/share/rapp_core_agent/cfg
```
Edit file ```applications.yaml```. If you want to add hz package e.g: ```test-1.0.0.hz``` associated with a word ```test`` then inside a file append the line:
```
test: test-1.0.0.hz,
```

Add this before ```exit: exit```. The ```applications.yaml``` should look like the following:
```
applications: {
hello: helloworld-1.0.0.hz,
email: voicemail-1.0.0.hz,
test: test-1.0.0.hz,
exit: exit
}
```

-----
[Home](https://github.com/rapp-project/rapp-robot-nao/wiki) | [Previous](https://github.com/rapp-project/rapp-robot-nao/wiki/sending-hz-to-repository)