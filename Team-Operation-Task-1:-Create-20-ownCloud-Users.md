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

