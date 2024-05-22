https://www.digitalocean.com/community/tutorials/how-to-install-bacula-server-on-ubuntu-14-04#configure-bacula-director


Install with this command 

```sudo apt-get install bacula-server bacula-client```



# Bacula vs Rsync

Bacula has built in scheduling that allow for automated or incremental backups. Rsync does not have any built like that and instead must be used with other scheduling tools like cron jobs.

Bacula has a catalog database to keep track of the backed up files which can allow for easer restores and queries, Rsync doesn't have this feature and files it backs up have to be tracked manually 
