We have a backup server which we can test how to restore our Management, Database, and App servers.

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/104882397/457c14e5-df2e-4296-81fd-7ecfe3c61762)


## Restore Management server


restore-mgmt

```
#!/bin/bash

# Define source and destination directories
SOURCE_DIR="group-c@20.211.153.89:/home/group-c/mgmt-c/"
DEST_DIR="/home/group-c/mgmt-c/"

# Run rsync to grab the latest backup
sudo rsync -av "$SOURCE_DIR" "$DEST_DIR"

# Uncompress the latest backup
cd "$DEST_DIR""/rsync_backup/"
sudo tar -xzvf $(ls -t | head -n1) -C ./

```


restore-to-mgmt.sh

```
#!/bin/bash

# Define source and destination directories
SOURCE_DIR="/home/group-c/mgmt-c/rsync_backup/"
DEST_DIR="group-c@mgmt-c:~/testing_restore/"

# Run rsync to transfer files from the backup server to the app server
sudo rsync -av "$SOURCE_DIR" "$DEST_DIR"

sudo rm -r "$SOURCE_DIR"/*


```


## Restore Database server


## Restore App server

On the backup server

restore-app.sh

```
#!/bin/bash

# Define source and destination directories
SOURCE_DIR="group-c@20.211.153.89:/home/group-c/app-c/"
DEST_DIR="/home/group-c/app-c/"

# Run rsync to grab the latest backup
sudo rsync -av "$SOURCE_DIR" "$DEST_DIR"

# Uncompress the latest backup
cd "$DEST_DIR"
sudo tar -xzvf $(ls -t | head -n1) -C ./


```

restore-to-app.sh

```
#!/bin/bash

# Define source and destination directories
SOURCE_DIR="/home/group-c/app-c/"
DEST_DIR="group-c@app-c:~/testEtc/"

# Run rsync to transfer files from the backup server to the app server
sudo rsync -av "$SOURCE_DIR" "$DEST_DIR"

sudo rm -r "$SOURCE_DIR"/*

```

This is restore_checks added to the app-c server

```
#!/bin/bash

handle_error() {
    local message="$1"
    echo "Error: $message" >&2
    exit 1
}

# Function to check if a command is available
check_command() {
    local command_name="$1"
    if ! command -v "$command_name" &> /dev/null; then
        handle_error "$command_name is not installed or not in the PATH."
    fi
}

# Function to check if a service is active
check_service() {
    local service_name="$1"
    if ! systemctl is-active --quiet "$service_name"; then
        handle_error "$service_name is installed but not running."
    fi
}
# Check if Puppet is installed and working
#check_command "/opt/puppetlabs/bin/puppet"
#sudo /opt/puppetlabs/bin/puppet agent --test
#PUPPET_EXIT_STATUS=$?
#if [ $PUPPET_EXIT_STATUS -ne 0 ]; then
#    handle_error "Puppet is installed but not functioning correctly. Exit status: $PUPPET_EXIT_STATUS"
#else
#    echo "Puppet check passed. Exit status: $PUPPET_EXIT_STATUS"
#fi

# Check if MySQL client is installed and running
check_command "mysql"
check_service "mysql"

# Check if PHP 7.4 is installed and Apache2 is running
check_command "php7.4"
check_command "apache2"
check_service "apache2"

echo "Software and service checks completed successfully."

```