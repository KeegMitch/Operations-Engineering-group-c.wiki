# Basic bash script ( used on mgmt server)

```
#!/bin/bash

# Define source directory
puppetlabs_dir="/etc/puppetlabs"

# Define destination directory
destination="$HOME/puppet_backup"

# Create the destination directory if it doesn't exist
sudo mkdir -p "$destination"

# Function to copy files and directories recursively
copy_recursive() {
    # Find files and directories under the specified directory and copy them recursively to the destination directory
    sudo find "$1" -type f -exec sudo cp -t "$2" {} +
    sudo find "$1" -type d -exec sudo cp -r -t "$2" {} +
}

# Copy all contents of /etc/puppetlabs to the destination directory recursively
copy_recursive "$puppetlabs_dir" "$destination"

# Calculate the size of the destination directory
size=$(sudo du -sh "$destination" | cut -f1)

echo "Total size of copied files: $size"

```
To run the script:
`sudo chmod +x puppet_backup.sh`
`./puppet_backup.sh`

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/612bf432-c061-4624-bccd-1e29676c2ac0)

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/0077a826-3d02-4b0c-b238-aa288a47730e)
