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




# Configure a Nagios contact inside Nagios module





# Testing alerts

