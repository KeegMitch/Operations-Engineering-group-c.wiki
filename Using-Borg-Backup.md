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

```
borg init --encryption repokey <username>@<remote_server>:<path/to/repository>
borg create <username>@<remote_server>:<path/to/repository>::my_server_backup /home
borg create my_archive_dir::my_snapshot_name dir1/ dir2/ file1.txt file2.txt etc
```


Create a script to automate regular backups using cron. The script would call borg create with the desired options. 


