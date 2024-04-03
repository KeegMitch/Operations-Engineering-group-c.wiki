## Issues

From this lab: [Nagios Hosts, Groups, Services Lab](https://github.com/KeegMitch/Operations-Engineering-group-c/wiki/Nagios-with-Puppet:-Adding-Hosts-and-Groups)

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/b4d273fa-6ff8-44be-8c98-f1c815d2d9e5)

It seems to be reading the nagios_core resource types we need but it's how we're configuring it

Looks like it may be where the module was installed that is the issue:

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/e78bf2bb-4b86-4b80-a2ae-d52a89f592ab)


`export PUPPET_MODULEPATH=/opt/puppetlabs/puppet/modules` (didn't work)


2. Nagios system down when adding service, test puppet agent worked:

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/32cdae75-63ed-4be7-9d9c-8d03dab8c38c)


## Solution

I fixed the module path thing:

`sudo puppet module install --modulepath /opt/puppetlabs/puppet/modules puppetlabs-nagios_core`

This is so that it's in the right module path, but i still get the same error

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/c3761d29-8734-4cec-ba69-a0bbaaf82dcb)

Update: Just realised you don't actually need to include it in site.pp or init.pp, now I get this:
![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/1f057efb-b29e-47d9-8ad3-f973f54cb87f)

For issue 2 I solved the error by adding the permissions mode to the service code: `mode => "0444",`

Now it runs again:

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/926fe88a-d82d-4978-ba37-1d7a3569d3fe)



