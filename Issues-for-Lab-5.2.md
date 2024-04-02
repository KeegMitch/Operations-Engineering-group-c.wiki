## Issues

From this lab: [Nagios Hosts, Groups, Services Lab](https://github.com/KeegMitch/Operations-Engineering-group-c/wiki/Nagios-with-Puppet:-Adding-Hosts-and-Groups)

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/b4d273fa-6ff8-44be-8c98-f1c815d2d9e5)

It seems to be reading the nagios_core resource types we need but it's how we're configuring it

Looks like it may be where the module was installed that is the issue:

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/e78bf2bb-4b86-4b80-a2ae-d52a89f592ab)


`export PUPPET_MODULEPATH=/opt/puppetlabs/puppet/modules` (didn't work)