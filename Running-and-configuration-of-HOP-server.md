[Home](https://github.com/rapp-project/rapp-robot-nao/wiki) | [Previous](https://github.com/rapp-project/rapp-robot-nao/wiki/Installation-of-required-libraries) | [Next](https://github.com/rapp-project/rapp-robot-nao/wiki/sending-hz-to-repository)

-----

## Running and testing server
   * Run HOP server:
```
/PATH_TO_SERVER_HOP/hop -v -g -p 9999
```
   * Test if server is working, press <a href="http://localhost:9999/hop">here</a> to test it!

## Create hop account
   * Follow the instructions given by <a href="http://localhost:9999/hop">a hop server</a> 

### HOP configuration
   * After generating the HOP configuration file with the Wizard weblet,
disable access restriction for the anonymous user. Go to the
'~/.config/hop/' directory and edit the 'wizard.hop' file, so
it now contains the following expression:

```(add-user! "anonymous" :directories (quote *) :services (quote *))```

-----
[Home](https://github.com/rapp-project/rapp-robot-nao/wiki) | [Previous](https://github.com/rapp-project/rapp-robot-nao/wiki/Installation-of-required-libraries) | [Next](https://github.com/rapp-project/rapp-robot-nao/wiki/sending-hz-to-repository)