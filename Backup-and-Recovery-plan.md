**RT Tickets:** [#855](https://rttest.ict.op.ac.nz/Ticket/Display.html?id=855)

# Backups

### What are we backing up?

- `Mgmt` Server: 
> The puppet config files.
>  - All of our puppet modules
>  - Puppetserver and Puppet service  (in other words find a way to 
>  - Nagios config

- `App` Server:
>  - ownCloud web server
>  - all the php 7.4 config, apache2
>  - puppet service
>  - Nagios NRPE

- `DB` server:  
>  - MariaDB service
>  - all the databases that are on the server, especially the owncloud one that we need for our app server
>  - puppet service
>  - Nagios NRPE
 

- `Backup` Server:
> - Backups of our testing backups to the storage server
> - Using this server as a place to restore our servers

### How often do we backup?

- Once a week a full backup of the servers. To do this we might use the Rsync or Borg backup utility to handle any changes in the servers

- With a more common backup of once a day for more critical data e.g puppet configs, owncloud data


### Where do we backup to?

Storage server, but while testing we also used the Backup server


### What tools are we using?

- For our full server backups, [BorgBackup](https://github.com/KeegMitch/Operations-Engineering-group-c/wiki/Using-Borg-Backup), [Rsync](https://github.com/KeegMitch/Operations-Engineering-group-c/wiki/Rsync-backups), Tar.gz files, crontab to help automate backups, SCP to backup and storage 
- Bash scripts for backing up our servers which are being automated by crontab
- For our database server, we can use mysqldump to make an sql file to backup our databases
- Rsync, and Tar compression. We are using both a manual method to test out that everything actually works properly, then automate our script using puppet modules

- [Backup config](https://github.com/KeegMitch/Operations-Engineering-group-c/wiki/Backup-server-config) page

# Recovery procedures


In the event of a total Data loss/the server going down for a server we can use Rsync/Borg Backup to preform a full back up (If on a new server may have to update the etc/hosts file to up date the IP address there.  To test our restoration process we will use our backup server

## Things to restore

 ### DB server
 
 - MariaDB service
 - all the databases that are on the server, especially the owncloud one that we need for our app server
 - puppet service
 - Nagios NRPE
 
 ### Mgmt server
 
 - All of our puppet modules
 - puppetserver service
 - Nagios
 
 
 ### App server
 
 - ownCloud web server
 - all the php 7.4 config, apache2
 - puppet service
 - Nagios NRPE
 

