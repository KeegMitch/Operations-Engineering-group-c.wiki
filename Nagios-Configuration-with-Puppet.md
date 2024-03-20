# What does Nagios do in the context of our 4 servers?

Nagios is a tool that monitors multiple servers, and network services like HTTP, HTTPS, SSH, and many other protocols. It also monitors things like disk usage, CPU load, which users are logged in, running processes/systems and RAM/memory usage.

When Nagios detects a problem, it sends out alerts for system administrators to promptly fix any critical errors in our servers that arise before they escalate into bigger problems. 


# Setting up a Nagios Module


1. Create a Module structure in the ```etc/puppetlabs/code/modules```  directory


```
modules/nagios/files
modules/nagios/templates
modules/nagios/manifests
modules/nagios/manifests/install.pp
modules/nagios/manifests/service.pp
modules/nagios/manifests/config.pp
```

2. Create the Install class

Should create a nagios group and user. It should also install the nagios3 package

```
Placeholder
```


# Apply the Nagios Module

Only on `mgmt` server





