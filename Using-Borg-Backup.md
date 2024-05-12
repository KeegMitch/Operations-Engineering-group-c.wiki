# Borg backup

For our full server backup we decided to use borg backup over using rsync

Reasons for choosing Borg Backup over rsync: 

- Encryption: Borg encrypts your backups before storing them, unlike rsync which doesn't encrypt data by default
- No duplicate backup data: Rsync stores duplicate data 
- Versioning: rsync only keeps the latest version of your files, where as borg keeps multiple different versions




## Installation

on all 4 of our servers:

`sudo apt install borgbackup -y`

check that the version is consistent:

`borg --version`

should be borg 1.1.15 for all the servers, works on both Ubuntu 18.04 and Ubuntu 20.04



## Setup

Resources:

- https://www.joshknows.com/blog/87/BorgBackupFromAGitUserAposSPerspective 

- https://borgbackup.readthedocs.io/en/stable/book.html 

https://borgbackup.readthedocs.io/en/stable/usage/init.html


For the initial setup, you need to create the encryption key on backup server and initialise a repository within the backup server

create the full_backups directory

`sudo borg init --encryption repokey-blake2 /home/group-c/full_backups`

You'll be prompted to enter a strong passphrase during initialization. This passphrase protects the encryption key.

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/656b1bdc-7c57-4c85-a314-4947515a84c0)




## Backup our servers

Create a script to automate regular backups using cron. The script would call borg create with the desired options. 