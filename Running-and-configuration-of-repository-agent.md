Base: [Nao tutorials](https://github.com/rapp-project/rapp-robot-nao/wiki/Nao-Tutorials)
Prev: [Preparation of repository agent](https://github.com/rapp-project/rapp-robot-nao/wiki/Preparation-of-repository-agent)
Next: [Installation of virtual machine](https://github.com/rapp-project/rapp-robot-nao/wiki/Installation-of-virtual-machine)

# Running and configuration of repository agent
## Running and testing server
   * Run HOP server:
```
/PATH_TO_HOP/hop -p 9999
```
   * Test if server is working, <a href="http://localhost:9999/hop">test</a>

## Create account
   * Follow the instructions given by <a href="http://localhost:9999/hop">a hop server</a> 

Należy zmienić uprawnienia użytkownika anonymous tak by miał dostęp do wszystkich serwisów.
``` wyedytować plik wizard.hop -> :services (quote*)```