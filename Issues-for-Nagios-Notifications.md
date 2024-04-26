Referring to [Lab 7.1](https://github.com/KeegMitch/Operations-Engineering-group-c/wiki/Nagios-Slack-Notifications)

## Problems we're facing

1. Nagios ppt_contactgroups and ppt_contacts not consistent with permissions which breaks the server

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/924d1a12-8a49-49cf-a557-05a5ed08e368)

Solution: Added permissions to those files that are being created via the nagios puppet module

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/068d63cb-180b-43c8-8ddc-a3aff0f79dcc)


2. Another issue we had is that the manual command notification works but not the nagios one, turns out in the nagios puppet config you have to add contact_groups as "slackgroup", and the root disk check service contact group to 'slackgroup'

```
nagios_host { "db-c":
    target                => "/etc/nagios3/conf.d/ppt_hosts.cfg",
    alias                 => "db",
    check_period          => "24x7",
    max_check_attempts    => 3,
    check_command         => "check-host-alive",
    notification_interval => 30,
    notification_period   => "24x7",
    notification_options  => "d,u,r",
    mode                  => "0444",
    contact_groups        => 'slackgroup',
 }

```

In the services on I changed the contact_group from "admins" to "slackgroup"

```
nagios_service {"root_disk_check":
  service_description => "Root Disk Space",
  hostgroup_name => "Remote-Disks",
  target => "/etc/nagios3/conf.d/ppt_services.cfg",
  check_command => "check_nrpe!check_sda1",
  max_check_attempts => 3,
  retry_check_interval => 1,
  normal_check_interval => 5,
  check_period => "24x7",
  notification_interval => 30,
  notification_period => "24x7",
  notification_options => "w,u,c",
  contact_groups => "slackgroup",
  mode => "0444",
}
```

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/f76d0c36-ef6f-405f-a05d-61ad403c4c5d)


3. The command for the sda check isn't changing back when applying the puppet agent after the testing the root disk check warning

- Tried editing it on db server but it keeps changing back to 92% and 90% 

- Tried deleting the file and reapplying the changes in puppet but that still didn't work





4. Connection issues with mgmt server with port 5666, the nrpe port, and port 8140 (the puppet port)

Referring to this concern, hence the null information on mgmt-c's disk using: `/usr/lib/nagios/plugins/check_nrpe -H mgmt-c -c check_sda1`


![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/35f4218f-2f5c-4846-a61c-d6ae2bb9f5e3)

but works on the other 3 servers:

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/8a00393d-501f-41a8-85c6-1f6f36e9996c)




Potentially traffic blocking 8140 with the way the security rules are set up on Azure?
![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/2841b2d0-7dbc-44de-a6eb-673093cefa57)



Done some more research and it seems to be pointing to either changing an existing rule that's blocking access or creating a new rule to allow access to the ports 5666 and 8140. So far haven't found a way to create or change the rules form the mgmt-c command line without being able to access the azure portal.  