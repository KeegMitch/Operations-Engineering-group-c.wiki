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