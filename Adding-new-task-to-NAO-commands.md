Base: [Nao tutorials](https://github.com/rapp-project/rapp-robot-nao/wiki/Nao-Tutorials)
Prev: [Rapp API functions](https://github.com/rapp-project/rapp-robot-nao/wiki/Rapp-API-functions)

# Adding new task to NAO commands
The main task of <a href="https://github.com/rapp-project/rapp-robot-nao/tree/master/rapp_core_agent">rapp_core_agent</a> package is:
   * control Nao robot
   * obtain the information from user which application has to be downloaded 
   * download and install RApps 

## Edit source code to obtain information from user 
If you want to add a new task to Rapp Store, e.g voicemail then you should modify <a href="https://github.com/rapp-project/rapp-robot-nao/blob/master/rapp_core_agent/src/core_agent.cpp">source code</a>

### Add new command to a dictionary
In a method <b>GetCommand</b> add the new command to a dictionary, e.g voicemail:
```
std::string dictionary_ [3] ={"rapp", "exit", "voicemail};
```

### Obtain the name of hz package
Add new else-if statement in the <b>sendRequest</b> method. Set the name of package that will be downloaded from Rapp Store:
```
// some code
else if(name == "voicemail")
    name = "voicemail-1.0.0.hz";
// some code
```