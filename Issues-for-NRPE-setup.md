# Problems we're facing

For this [lab](https://github.com/KeegMitch/Operations-Engineering-group-c/wiki/Nagios-Checks-with-NRPE)

1. Getting puppet to generate nrpe.cfg in the DB server

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/af77ae60-1440-437f-b0de-7a6cb02bc7f2)


![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/d4da2bfa-5ba1-4c01-9a03-b72a4e980a25)

`/usr/lib/nagios/plugins/check_nrpe -H mgmt-c -c check_sda1`
`/usr/lib/nagios/plugins/check_nrpe -H db-c -c check_sda1`

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/a6aa8a9a-cfa8-45b0-8e9b-073b7a0054ed)

Update: turns out we're meant to have the nagios-nrpe-plugin installed on the mgmt server (not the db) and on the **`nagios`** module not the nrpe module on puppet!

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/af38054f-f52d-44f3-bee4-4db20b4e6adf)

2. As it stand our nagios3 service isn't running properly because of nagios-plugins  config errors:

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/c8c0a816-b85e-4e95-9284-6f485bf0eb07)

**Fixed:** I fixed error #2 in the problems section, I got nagios3 running again, turns out when i comment out the hostgroups and services for the nrpe lab (did this to fix other errors) it was still in the `ppt_hostgroups.cfg` and `ppt_services.cfg` file so i edited those files and just removed the remote disk service and the associated hostgroup. 

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/965e2718-d4ed-40e3-897c-8125a67dfba7)

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/bf81d729-27cf-4e0b-921c-32063493c2e2)


3. Currently we have our Remote-Disks hostgroup showing up on the web server with just db-c for now:

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/661ee903-9875-497b-a301-38dca309bc7f)

Issue here is that when we apply the remote disk service, not only it doesn't apply immediately but when restarting nagios the whole thing crashes with errors. The issue is likely something to do with our remotedisk service in config.pp but at this stage we don't know what's causing it to crash.

We can manually run the check_nrpe command with the warning, however doesn't show up on our web server:

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/d7ea5ce5-841d-4d8c-a43e-56d41457d0b2)


Mgmt-c is showing the critical warning on the dashboard, I think this is because it can not run the check_sda1 on itself


![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/104882397/c54d551e-8121-4d8b-b763-ed4620979ad1)


![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/104882397/5b8280bb-ac91-497a-a24b-fb3d716a6dbf)



# Attempted solutions

This is regarding the connection error

### iptables firewall

Double check that connections are allowed in port 5666

`sudo iptables -L -n`

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/63b09557-67f8-4c7d-b7af-105beda7eb70)


Adding the rule from db server:

`sudo iptables -I INPUT -p tcp --dport 5666 -s 10.2.0.6 -j ACCEPT`


`sudo iptables-save`


Check:

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/d181a465-3417-4c61-8dfe-fad2ca890ac3)


Restart the nagios-nrpe-server


Tried the ufw firewall but that didn't work either

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/220b14d0-eb2d-4868-8cf8-99afb81bdf77)


The reason it wasn't working is because the nrpe service was not installed on the mgmt server, had to update the site.pp to include nrpe under mgmt-c and remove the ensure nagios user and group from the nrpe install.pp because it caused a conflict with nagios install.pp

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/104882397/2a1f0d4b-6907-48cf-b640-67f73389d20d)

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/104882397/382c88b0-8ed5-46ed-93dc-ea67f6a81ab8)


