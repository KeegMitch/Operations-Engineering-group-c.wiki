# How to change your server hostname on Ubuntu 18.04 LTS

1. Go to the hostname file here, `sudo nano /etc/hostname` if using nano editor, if using vim `sudo vim /etc/hostname`
2. If there is any occurence to your old hostname for example if your hostname is "labvm-3" , edit the hosts file, `sudo nano /etc/hosts` or `sudo vim /etc/hosts`
3. Use the command `sudo reboot` which will close putty, reopen the server and login, The screenshot below is the new hostname for the database server, "db-c"

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/f95bafe0-a6f1-4527-bd8e-d5846fabac64)


