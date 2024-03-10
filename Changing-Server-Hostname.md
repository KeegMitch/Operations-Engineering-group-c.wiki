# How to change your server hostname on Ubuntu 18.04 LTS

1. Go to the hostname file here, `sudo nano /etc/hostname` if using nano editor, if using vim `sudo vim /etc/hostname`
2. If there is any occurence to your old hostname for example if your hostname is "labvm-3" , edit the hosts file, `sudo nano /etc/hosts` or `sudo vim /etc/hosts`
3. Use the command `sudo reboot` which will close putty, reopen the server and login, The screenshot below is the new hostname for the database server, "db-c"

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/f95bafe0-a6f1-4527-bd8e-d5846fabac64)

4. Make sure you ping the hostname and the private IP address to make sure you can connect to the other servers:


![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/36382ef0-97e6-46ff-a9f6-ef8d5d884dfe)

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/675fe3e9-c981-4e13-aea4-ae3f05a58ba6)


## Changing the DNS domain to foo.op.ac.nz

1. Go on to the hosts file: `sudo vim /etc/hosts`

2. Add the DNS domain into the IP address so that it's recognised by other servers, make sure you do this on all servers:

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/a193974f-e7df-4435-bc20-9e5c33b762a2)

3. `nslookup` to exactly that url 

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/20414a37-e24c-44e6-a291-91d4bb2a9ab0)

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/36cf1f7a-bc38-4cee-9cb6-a9b8da0b1164)








