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
sudo tar -czvf "$HOME/mgmt_backups/$archive_name" "$puppet_dir"

if [[ $? -eq 0 ]]; then
echo "Backup created: $HOME/mgmt_backups/$archive_name"
fi

# automated by the crontab as well that runs every day at 9:15am (testing)
# 15 9 * * * ~/puppet_backup.sh

# Calculate the size of the archive (relevant for git repositories as there's a 100MB size limit per git commit)
# size=$(sudo du -h "$HOME/mgmt_backups/$archive_name" | cut -f1)
# echo "Archive size: $size"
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
- Add your backup script inside the file, e.g. the puppet backup script above: `0 4 * * * ./puppet_backup.sh  # Run every day at 4pm NZT/4am UTC`
- check that it's listed in the list of scheduled tasks: `sudo crontab -l`

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/e20add6f-463d-45ff-89a1-7b0c4d86451e)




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


## Put it in our Github repo
_Work in progress until this is figured out .._

**Note`** I've tried to clone the repo directly in the server to test this out, but there seems to be an issue with the way SSH works within it in terms of pushing and pulling changes to the repo directly, so I think the best way to put it into the repo at the moment would be using WinSCP and clone the repo on our local computer and make changes there. Only thing is how to do this with the gateway server


