Issues page [here](https://github.com/KeegMitch/Operations-Engineering-group-c/wiki/Issues-for-Nagios-Notifications)
# Set up the Slack plugin for Nagios

1. Install the Perl modules `libwww-perl` `libcrypt-ssleay-perlby` adding to `install.pp` in the nagios module. Apply using the puppet agent command.

```
 package { "libwww-perl":
                ensure => present,
        }

 package { "libcrypt-ssleay-perl":
                ensure => present,
        }
```

I've double checked that they're installed using `dpkg -l`

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/2a22a49b-7c60-40f9-bb38-4a4a26645ebf)




# Configure a Nagios contact inside Nagios module





# Testing alerts

