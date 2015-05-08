Base: [Nao tutorials](https://github.com/rapp-project/rapp-robot-nao/wiki/Nao-Tutorials)
Prev: [Configuration and copying libraries on NAO robot](https://github.com/rapp-project/rapp-robot-nao/wiki/Configuration-and-copying-libraries-on-NAO-robot)
Next: [Preparation of core agent](https://github.com/rapp-project/rapp-robot-nao/wiki/Preparation-of-core-agent)

# Running ROS and HOP on NAO
## Running rosbridge
Run the following script
```
bash /home/nao/ws_rapp_nao/src/rapp-robot-nao/scripts/nao_scripts/nao_launch_bridge.sh
```

## Running Hop server
   
### Get store_interaction.js file from <a href="https://github.com/rapp-project/rapp-applications/blob/master/nao/hz_packages/store_interaction.js">repository</a>

### Edit store_interaction.js file
RAPPStoreURL is a path to a hz packages stored in RAPP Store. Edit file store_interaction.js to set a correct path. RAPPStoreURL contains:
      * RAPPSTORE_IP_ADDREES
      * PORT
      * PATH_TO_HZ_PACKAGES
   * exemplary path:
      * RAPPStoreURL = "http://192.168.0.117:9999/home/max/rapp/hz_packages/hz/"

### Run hop server
```
# invoke on NAO
bash /home/nao/ws_rapp_nao/src/rapp-robot-nao/scripts/nao_scripts/nao_launch_hop_client.sh
```