# How to change your server hostname on Ubuntu 18.04 LTS

1. Go to the hostname file here, `sudo nano /etc/hostname` if using nano editor, if using vim `sudo vim /etc/hostname`
2. If there is any occurence to your old hostname for example if your hostname is "labvm-3" , edit the hosts file, `sudo nano /etc/hosts` or `sudo vim /etc/hosts`
3. Use the command `sudo reboot` which will close putty, reopen the server and login, The screenshot below is the new hostname for the database server, "db-c"

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/f95bafe0-a6f1-4527-bd8e-d5846fabac64)

4. Make sure you ping the hostname and the private IP address to make sure you can connect to the other servers:


![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/36382ef0-97e6-46ff-a9f6-ef8d5d884dfe)

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/675fe3e9-c981-4e13-aea4-ae3f05a58ba6)


## Changing the hosts file 

1. Go on to the hosts file: `sudo vim /etc/hosts`

2. Add the hostname into the **public** IP address so that it's recognised by other servers, make sure you do this on all servers:

In Management server: 

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/0bb64590-318c-4c13-b7e4-88a4f1e0f8b5)

In DB server:

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/b1b9c088-641b-4179-b71d-94a8eda32e47)




3. Make sure it's consistent with the hostname in /etc/hostname, this will be important when mapping them to configure puppet

In Management server:

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/e8744865-47f6-4230-b4c1-9cbed309dc68)


In DB server:

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/f500aa71-d00a-422b-a781-2e4feebed11a)



4. Testing that the servers can communicate with each other

`ping`: Note that only the private addresses work and not public, but the hostnames work

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/4afac7dc-1b69-4e5a-8c8f-76867cb16222)

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/47ead7d2-ed58-47d6-8759-208ccf41391f)

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/7631b34f-c6d9-4239-8ac7-e16add7016e3)

**Issue:** we can't ping the db-c hostname but it works on nslookup and the private ip address

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/061c7587-a911-4745-a50d-dceee9bc9eb3)



`nslookup`

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/74e4c433-c9c7-4ed3-9627-075587fa817d)

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/17e4af74-846b-4f8b-9a5e-fb7e4d559c24)












