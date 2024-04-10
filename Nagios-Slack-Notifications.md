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
- I've double checked that they're installed using `dpkg -l`

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/2a22a49b-7c60-40f9-bb38-4a4a26645ebf)



2. Generate a token from Slack 

- On the Operations Engineering 2 workspace on the Slack app, there is an App menu, click `Add apps` and you should see Nagios there

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/6c30bd81-dab6-49ce-9e42-4f21fa099797)

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/5cca886f-029e-41e2-bb9f-23fdff720834)


- Click on the Nagios app which should direct you to the Slack app directory, click `Add to Slack`, then `Add Nagios Intergration`
From there this will give you Setup instructions and Intergration settings with the token that's generated. Don't forget to save the settings!




# Configure a Nagios contact inside Nagios module





# Testing alerts

