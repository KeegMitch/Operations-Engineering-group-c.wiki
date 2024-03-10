## SSL Certificate

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/461ca2ed-aabb-4f12-999b-76973c449a60)
 

                      
![fix and uninstall mgmt server](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/1077fd93-a955-46b9-8796-91c4eaa60ae5)

Strictly following inmstructions labelled in the Puppet Server Documentation
![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/ba14bb96-99de-4777-b821-b582f61457f5)

also can't get this working currently: `puppetserver ca setup`

## puppet.conf
There appears to be two puppet.conf files, one in `/etc/puppet/puppet.conf` , where the master is, and the other in the `/etc/puppetlabs/puppet/puppet.conf`. The issue is that they're both on the DB server rather than the mgmt.

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/c5305eba-0d2e-44b6-99ff-954b98253b3d)

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/00e15b9c-1644-410d-83c7-2a88f8d319c5)

on the mgmt server:

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/80e49778-7048-4a4b-954e-373ad6374e78)


![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/ee443996-b9f1-494b-999b-ba35685bf734)

Solution to above screenshot: `sudo apt remove --purge puppet-master`

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/28bbdd90-2080-4c28-8c7e-c757ead339fe)





User this command to get rid of puppet and puppetserver

```sudo apt-get purge puppet-agent puppetserver```
