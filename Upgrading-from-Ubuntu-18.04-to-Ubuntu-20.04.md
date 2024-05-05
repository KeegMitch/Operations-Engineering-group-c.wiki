# How to upgrade


Use this command to check if the system is up to date


```sudo apt update && sudo apt upgrade```


Open the TCP port 1022 to allow the upgrade


```sudo ufw allow 1022/tcp comment 'Temp open port ssh tcp port 1022 for upgrade'```


This command will update the Ubuntu to the latest release(20.04 for us). When this command is running you will be prompted several times. Do you want to be notified of each individual service that needs to restart?, Do you want to replace existing config files, Make sure you opt to keep all files.


```sudo do-release-upgrade```

We were also prompted on whether we would like to remove unneeded files but we kept them just in case removing them caused issues with another service.
 