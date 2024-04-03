Carrying on from the last lab [here](https://github.com/KeegMitch/Operations-Engineering-group-c/wiki/Nagios-with-Puppet:-Adding-Hosts-and-Groups)

As the service appears to not be working, we need to check the config:

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/b2d73643-013b-4751-b656-9643f8a080a2)



![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/4fb4e5d6-b8c0-46f8-ae3b-52dae214cb8f)


This command check below is the same command we put in our nagios service for MariaDB:

```/usr/lib/nagios/plugins/check_mysql -H '$HOSTADDRESS$' -u '$ARG1$' -p '$ARG2$' '$ARG3$'```


1. To do this, log onto your database server and open a MariaDB shell, then run the following SQL statement:

`sudo mysql -u root -p`

Password is whatever your sudo password is


![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/104882397/890b8005-05e4-4e1e-a815-ed889c640938)



```
CREATE USER 'nagios'@'mgmt-c' IDENTIFIED BY 'mypasswd';


GRANT SELECT ON nagiosdb.* to 'nagios'@'mgmt-c' IDENTIFIED BY 'mypasswd';
```

2. Command to see if changes let db-c connect, try restarting mariadb on the db server

`/usr/lib/nagios/plugins/check_mysql -H db-c -u nagios -p mypasswd`


![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/104882397/0dc7219b-0ac0-46e5-bda8-968dbfb598a6)

3. Replace the check command in the mariadb service from `config.pp` file to this: `check_command => 'check_mysql_cmdlinecred!nagios!mypasswd',`



Now the MariaDB critical error is resolved:

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/a3a37c33-9a7f-447a-9cfe-2ed41ccb889f)

