# How to change your server hostname on Ubuntu 18.04 LTS

1. Go to the hostname file here, `sudo nano /etc/hostname` if using nano editor, if using vim `sudo vim /etc/hostname`
2. If there is any occurence to your old hostname for example if your hostname is "labvm-3" , edit the hosts file, `sudo nano /etc/hosts` or `sudo vim /etc/hosts`
3. Use the command `sudo reboot` which will close putty, reopen the server and login, The screenshot below is the new hostname for the database server, "db-c"

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/f95bafe0-a6f1-4527-bd8e-d5846fabac64)

4. Make sure you ping the hostname and the private IP address to make sure you can connect to the other servers:


![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/36382ef0-97e6-46ff-a9f6-ef8d5d884dfe)

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/675fe3e9-c981-4e13-aea4-ae3f05a58ba6)


## Changing the DNS domain to foo.op.ac.nz

When an SSL certificate is generated with puppet, it uses the FQDN (Fully Qualified Domain Name) as the default hostname. Based on the instructions of configuring Puppet, we want the domain name to be changed to `mgmt-c.foo.op.ac.nz` and `db-c.foo.op.ac.nz`

1. Double check the `nslookup` command to see what the current domain name is:

From DB server to MGMT server:

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/b0464d15-ff17-45bf-bf54-ac7056da54bb)

From MGMT server to DB server:

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/02dbd216-53d3-4078-abac-c3d96f6d8b48)

2. 





