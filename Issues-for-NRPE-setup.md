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



