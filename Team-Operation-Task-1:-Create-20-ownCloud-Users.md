## Team Operation Task 1: Create 20 ownCloud Users

Ticket: [#895](https://rttest.ict.op.ac.nz/Ticket/Display.html?id=895&results=0586fa35ccf36ea292bd176636183324)

Resources: https://doc.owncloud.com/server/next/admin_manual/configuration/server/occ_command.html
https://doc.owncloud.com/server/next/admin_manual/configuration/server/occ_command.html#creating-users 

- First Issue I've noticed is that in the app server the php version has changed into 8.3 rather than 7.4 which was configured

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/3ec6f129-40ee-42b0-b830-56370b05618f)

Solution: `sudo update-alternatives --config php`

Press 1 to change it back to php 7.4

### Testing before making a script

This works, gotta find my way around doing this in a script and making the passwords as secure as possible

`sudo -u www-data php /var/www/owncloud/occ user:add testuser`

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/d343ca3e-7245-4292-b127-1972250181c0)



```
#!/bin/bash

#generate a secure password
generate_password() {
  tr -dc 'A-Za-z0-9!@#$%^&*()-_=+{}[]<>?~' < /dev/urandom | head -c 16
}

# File to save the usernames and passwords
OUTPUT_FILE="owncloud_users.txt"

#output file is empty before starting
> "$OUTPUT_FILE"

# Loop to create 20 users
for i in $(seq 1 20); do
  USERNAME=$(printf "ocuser%02d" $i)
  PASSWORD=$(generate_password)
  export OC_PASS="$PASSWORD"
  sudo -E -u www-data php /var/www/owncloud/occ user:add --password-from-env --display-name="$USERNAME" "$USERNAME"
  echo "$USERNAME: $PASSWORD" >> "$OUTPUT_FILE"
done

echo "User creation completed. Credentials are saved in $OUTPUT_FILE."

```

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/104882397/d1d4cbbc-ae2d-432b-a06f-0134b52d64ad)
![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/104882397/6c3c0828-4fda-4ad2-91fd-25d425f29b87)


**Note:** When ownCloud has a user created with a password, the password is automatically hashed using the bcrypt algorithm and stored inside the owncloud database

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/84b2ab70-70e0-495b-8c52-8ed8d1d598c0)
