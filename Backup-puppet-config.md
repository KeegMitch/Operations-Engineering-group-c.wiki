We'll add to this later when we get up to labs involving backups and recovery but since we've had issues with our mgmt server regarding puppet we'll make a simple script now  to back up our puppet config files using SCP

For the SCP, do this with the OP network using the mgmt IP.

## Basic bash script (This one is used on mgmt server)

```
#!/bin/bash

# Define source directory
modules_dir="/etc/puppetlabs/code/modules"
site_pp="/etc/puppetlabs/code/environments/production/manifests/site.pp"

# Get the current date and time in YYYY-MM-DD_HH-MM-SS format
current_datetime=$(date +"%Y-%m-%d_%T")

# Define destination directory
destination="$HOME/mgmt_backups/puppet_filebackup_$current_datetime"

# Create the destination directory if it doesn't exist
sudo mkdir -p "$destination"

# Function to copy files and directories recursively and updating the files
copy_recursive() {
    # Find files and directories under the specified directory and copy them recursively to the destination directory
    sudo find "$1" -type f -exec sudo cp -uf -t "$2" {} +
    sudo find "$1" -type d -exec sudo cp -ur -t "$2" {} +
}

# Copy all contents of /etc/puppetlabs to the destination directory recursively
copy_recursive "$modules_dir" "$destination"

# copy site.pp code as well
copy_recursive "$site_pp" "$destination"

# Calculate the size of the destination directory
size=$(sudo du -sh "$destination" | cut -f1)

echo "Total size of copied files: $size"



```
To run the script:
`sudo chmod +x puppet_backup.sh`
`./puppet_backup.sh`

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/612bf432-c061-4624-bccd-1e29676c2ac0)

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/0077a826-3d02-4b0c-b238-aa288a47730e)


## Put it in our Github repo
_Work in progress until this is figured out .._

**Note`** I've tried to clone the repo directly in the server to test this out, but there seems to be an issue with the way SSH works within it in terms of pushing and pulling changes to the repo directly, so I think the best way to put it into the repo at the moment would be using WinSCP and clone the repo on our local computer and make changes there. Only thing is how to do this with the gateway server