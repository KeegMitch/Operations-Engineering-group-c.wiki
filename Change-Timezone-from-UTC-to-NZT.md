As we found out while configuring cron jobs to [configure backups](https://github.com/KeegMitch/Operations-Engineering-group-c/wiki/Backup-server-config), the default timezone in our ubuntu servers is in UTC, as shown using the `timedatectl` and `date` commands:

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/f41c1039-090e-4bae-b0e9-b52758ece1c7)

- Use the following command to list available timezones: `timedatectl list-timezones`
You should be able to find the `Pacific/Auckland` timezone as that's the one we're going to use

- Use the following command to set the timezone: `sudo timedatectl set-timezone Pacific/Auckland`

- Check that the timezone has been updated by running `timedatectl` and `date`, should say NZST as the timezone

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/6317c3d6-e51f-409c-9043-59a30bdb3604)


- Restart the crontab service to apply to the new timezone: `sudo systemctl restart cron`

- Check that cron service has "NZST" as well: `sudo systemctl status cron`

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/7f52adcd-7a9b-415b-be55-5f07a115af41)




