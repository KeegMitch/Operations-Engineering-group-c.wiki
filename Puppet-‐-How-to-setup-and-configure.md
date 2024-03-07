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
![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/ad191339-4205-444b-92fd-d6756df0a4a7)

4. Generate an ssl certificate for it: 
`sudo /opt/puppetlabs/bin/puppetserver ca generate --certname mgmt-c.foo.org.nz`



Create this directory: `sudo mkdir /etc/puppet/code/environments/production/manifests`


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

2. To connect the puppet agent, first configure your environment PATH to access the puppet commands, otherwise you'll get a puppet command not found error.

`source /etc/profile.d/puppet-agent.sh`
`export PATH=/opt/puppetlabs/bin:$PATH`

3. 

References: https://www.bogotobogo.com/DevOps/Puppet/Puppet6-Install-on-Ubuntu18.0.4.php 

https://www.puppet.com/docs/puppet/6/install_agents#adding_executables_to_your_path 
