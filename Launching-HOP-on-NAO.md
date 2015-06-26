[Home](https://github.com/rapp-project/rapp-robot-nao/wiki) | [Previous](https://github.com/rapp-project/rapp-robot-nao/wiki/Running-core-agent)
 | [Next](https://github.com/rapp-project/rapp-robot-nao/wiki/Download-and-compilation-of-dynamic-agents)

-----

## Edit store_interaction.js file
The store_interaction.js file should be in /home/nao/ws_rapp_applications_nao/nao/hz_packages folder.

RAPPStoreURL is a path to a hz packages stored in RAPP Store. Edit file store_interaction.js to set a correct path. RAPPStoreURL contains:
   * RAPPSTORE_IP_ADDREES
   * PORT
   * PATH_TO_HZ_PACKAGES
   * exemplary path:
      * RAPPStoreURL = "http://192.168.0.117:9999/home/max/rapp/hz_packages/hz/"

Note: If RAPP store is not available you can configure your own PC to emulate RAPP store. 
In order to do it please follow the (adequate tutorials)[https://github.com/rapp-project/rapp-robot-nao/wiki/Installation-of-required-libraries].

## Run hop server
Clean weblets and hz/download folders in /home/nao/.config/hop folder:
```
rm /home/nao/.config/hop/weblets/* -rf
rm /home/nao/.config/hop/hz/download/* -rf
```

Launch hop service:
```
# invoke on NAO
bash /home/nao/scripts/nao_scripts/nao_launch_hop_client.sh
```

## Configure hop
If you haven't already configured hop server on Nao then open on your computer a web page:
```<NAO_IP_ADDRESS>:8080/hop``` and follow the instructions given by a hop server.

-----
[Home](https://github.com/rapp-project/rapp-robot-nao/wiki) | [Previous](https://github.com/rapp-project/rapp-robot-nao/wiki/Running-core-agent)
 | [Next](https://github.com/rapp-project/rapp-robot-nao/wiki/Download-and-compilation-of-dynamic-agents)