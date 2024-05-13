We'll add to this later when we get up to labs involving backups and recovery but since we've had issues with our mgmt server regarding puppet we'll make a simple script now  to back up our puppet config files in a script and put them in our git repo using SCP

For the SCP, do this with the OP network using the mgmt IP.

## Basic puppet backup bash script (This one is used on mgmt server)

```bash
#!/bin/bash

# Define source directories
puppet_dir="/etc/puppetlabs/"
# modules_dir="/etc/puppetlabs/code/modules"
# site_pp="/etc/puppetlabs/code/environments/production/manifests/site.pp"

# Get the current date and time
current_date=$(date +"%B_%d_%Y_%H%M%S")

# Define archive filename
archive_name="puppetbackup_$current_date.tar.gz"

# Create the mgmt_backups directory if it doesn't exist
backup_dir="$HOME/mgmt_backups"

if [ ! -d "$backup_dir" ]; then
    # Create the directory
    sudo mkdir -p "$backup_dir"
    echo "Directory $backup_dir created."
else
    echo "Directory $backup_dir already exists. Backing up puppet config ..."
fi

# Create a compressed tar archive directly from source files
# sudo tar -czvf "$HOME/mgmt_backups/$archive_name" "$modules_dir" "$site_pp"
sudo tar -czvf "$backup_dir/$archive_name" "$puppet_dir"

if [[ $? -eq 0 ]]; then
echo "Backup created: $backup_dir/$archive_name"

fi

# automated by the sudo crontab as well that runs every day at 6pm NZT / 6am UTC

# following commands in sudo crontab:
# HOME=/home/group-c
# 0 6 * * * home/group-c/puppet_backup.sh > logfile.log

```
To run the script:
`sudo chmod +x puppet_backup.sh`
`./puppet_backup.sh`

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/612bf432-c061-4624-bccd-1e29676c2ac0)

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/0077a826-3d02-4b0c-b238-aa288a47730e)

## Automate the script using the crontab task scheduler

[Crontab guru](https://crontab.guru/) is a good resource

**Note:** crontab works using the UTC timezone by default so any backups at 4pm NZT will be 4am UTC time, also you have to use sudo crontab 

So if you want to have things backed up double check the time syntax

- Open the crontab editor using `sudo crontab -e`, and select the `vim.basic` option
- Add the HOME environment variable from the script: `HOME=/home/group-c`
- Add your backup script inside the file, e.g. the puppet backup script above: `0 4 * * * /home/group-c/puppet_backup.sh`
- check that it's listed in the list of scheduled tasks: `sudo crontab -l`

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/e20add6f-463d-45ff-89a1-7b0c4d86451e)

You can redirect to a log as well, by default it uses an email thing, `0 4 * * * /home/group-c/puppet_backup.sh > logfile.log`


## Backup mgmt-c server script


```
#!/bin/bash

# Define destination directory
mgmt_backupdir="$HOME/mgmt_backups"
destination="$mgmt_backupdir/mgmt_c_backup_$(date +%B_%d_%Y)"

# Exclude these directories
exclude_dirs="/home/*/.cache /tmp /var/log /var/tmp"

# Create the destination directory (optional)
sudo mkdir -p "$destination"

# Archive everything except excluded directories
sudo tar -czvf "$destination.tgz" --exclude="$exclude_dirs" /


if [[ $? -eq 0 ]]; then
  echo "Full server backup completed! Archive: $destination.tgz"
fi


# to run the script: sudo chmod +x backup_mgmt_c.sh, then ./backup_mgmt_c.sh in your home directory

```




