# Set up puppetmaster on the management server

**Note:** The Puppet version we used in this example is 6.28.0

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/88f6a9c0-c87c-4aba-8338-eddb3ff352ee)


The puppetserver version used here is 6.20.0

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/c92b5d2a-0888-4cdc-8882-e0fa53f20551)



1. Install puppetmaster: `sudo apt-get install puppetmaster`

2. To configure your hostname, you need to edit the puppet config file, use the command: `sudo vim /etc/puppetlabs/puppet/puppet.conf`

3. Change the _`certname`_ part in the main section to this:

```
[main]
certname=mgmt-c.foo.org.nz
```
4. Create this directory: `mkdir /etc/puppet/code/environments/production/manifests/`


5. Go inside that directory above and create the file `site.pp`
6. Restart puppetmaster with the command, `sudo systemctl restart puppetmaster`


Had to remove puppet/puppetserver/puppetmaster with

```sudo apt remove puppet```

1.

```$ wget https://apt.puppetlabs.com/puppet6-release-bionic.deb```
```$ sudo dpkg -i puppet6-release-bionic.deb```
```$ sudo apt update```

Install puppetserver


```sudo apt-get install puppetserver```


Start Server


```sudo systemctl start puppetserver```

To check if the puppetserver is running 

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/104882397/e88e36c5-c51a-403e-8b8c-b5552c8e8123)


In /etc/puppetlabs/puppet is config file puppet.conf and ssl


# Install and connect an agent

1. Download and install the puppet agent using the following commands:
```bash
$ wget https://apt.puppetlabs.com/puppet6-release-bionic.deb
$ sudo dpkg -i puppet6-release-bionic.deb
$ sudo apt update

$ sudo apt-get install puppet-agent

```
![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/01ab8b84-b41c-44a3-a1a7-482421d1a196)

- Start the puppet agent: `sudo /opt/puppetlabs/bin/puppet resource service puppet ensure=running enable=true`

2. To add a puppet agent and create the SSL key, use this command: `sudo puppet agent --server=mgmt-c --no-daemonize --verbose --onetime`

Your output should look like this

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/7c92c1a7-1d57-4743-95c6-a29923ed90ea)

Reference: https://www.bogotobogo.com/DevOps/Puppet/Puppet6-Install-on-Ubuntu18.0.4.php 
