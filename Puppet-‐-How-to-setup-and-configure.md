# Set up puppetmaster on the management server

## Installation
**Note:** The Puppet version we used in this example is 6.28.0

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/88f6a9c0-c87c-4aba-8338-eddb3ff352ee)


The puppetserver version used here is 6.20.0

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/c92b5d2a-0888-4cdc-8882-e0fa53f20551)

**Make sure any version of puppet that exists is uninstalled and removed as it will conflict any version you're using.**
 If you need to do this , use this command: `sudo apt remove puppet`/`sudo apt remove puppetserver`, you may need to do `sudo apt autoremove` as well

1. Download the puppet version 6.2: 
```
sudo wget https://apt.puppetlabs.com/puppet6-release-bionic.deb
sudo dpkg -i puppet6-release-bionic.deb
sudo apt update
```
2. Install puppetserver: `sudo apt-get install puppetserver`

3. Start the puppertserver service: `sudo systemctl start puppetserver`

To check if the puppetserver is running 

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/104882397/e88e36c5-c51a-403e-8b8c-b5552c8e8123)


4. Before you go to the config, go to `sudo vim /etc/hosts`, and add the private ip addresses  of both the mgmt and db server (on the mgmt server itself) and the new dns name:  

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/104882397/c5210347-0f62-4ed5-a9f0-784947fd3f85)


![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/8fc67a81-56d6-4415-a346-caad416d1ef3)

5. Restart the puppetserver: `sudo systemctl restart puppetserver`


## Configuration

1. Edit the puppet.conf file in the directory above, Change the _`certname`_ part in the the end of the puppet.conf to this:

```
[main]
certname=mgmt-c.foo.org.nz
```
![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/bbaaa890-45fa-483b-bace-46c134db058d)
![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/104882397/feddc405-66aa-454b-b08b-db58813a14a4)


7. Create this directory: `sudo mkdir /etc/puppet/code/environments/production/manifests`
```
cd /etc/puppet
sudo mkdir code
cd code
sudo mkdir environments
cd environments
sudo mkdir production
cd production
sudo mkdir manifests
cd manifests
sudo touch site.pp
```


8. Go inside that directory above and create the file `site.pp`
9. Restart puppetmaster with the command, `sudo systemctl restart puppetmaster`





# Install and connect an agent

**Make sure any version of puppet that exists is uninstalled and removed in the db server as well as it will conflict any version you're using.**
 If you need to do this , use this command: ```sudo apt remove puppet```, you may need to do `sudo apt autoremove` as well

1. Download, install, and start the puppet agent service using the following commands:
```bash
wget https://apt.puppetlabs.com/puppet6-release-bionic.deb
sudo dpkg -i puppet6-release-bionic.deb
sudo apt update

sudo apt-get install puppet-agent
sudo systemctl start puppet

```
![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/01ab8b84-b41c-44a3-a1a7-482421d1a196)

2. Configure the puppet agent server using this command: `sudo nano /etc/puppetlabs/puppet/puppet.conf` (you can't use vim on the db server as it's uninstalled)

3. In the nano editor, add this to the end of the file:

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/104882397/99cb04b3-e4e3-4a45-be7f-d1d9a7c120cb)


4. Restart the puppet server: `sudo systemctl restart puppet`
5. Before checking the connection, go into the hosts file on the db server and enter the private ip address and the new dns hostname using the nano editor: `sudo nano /etc/hosts`

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/104882397/ef71aa8b-ce3c-4368-bade-52ccb76c85e7)


Restart the puppet agent: `sudo systemctl restart puppet`

6. Setup certificate 

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/104882397/15e44825-eecb-45bb-a272-50e61b6c1ad1)


![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/104882397/540cdb48-f7cd-459d-bbfc-d4c469a7199d)


7. Check that the connection is successful: `sudo /opt/puppetlabs/puppet/bin/puppet agent --server=mgmt-c --no-daemonize --verbose --onetime`

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/55e64436-9fa8-42b4-8730-9b5c5e4ffafe)

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/104882397/c6cc1dc8-a929-41ef-8695-9ffc9cf990ee)


![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/104882397/eef2cc9e-6d8b-4a4e-9a9c-c50e021e726a)


Sign the certificate for the database server in the `mgmt` server

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/265db49e-5ddb-4100-9cc9-e35f356cf6df)


## Add a node to site.pp on mgmt server

Path is: `/etc/puppetlabs/code/environments/production/manifests/site.pp`


```
node 'db-c.foo.org.nz' {
package { 'vim': ensure => present }
}
```

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/8a4b4c53-0fb1-431e-9501-c889c2e4b6cc)



### References: 

- https://www.bogotobogo.com/DevOps/Puppet/Puppet6-Install-on-Ubuntu18.0.4.php 

- https://www.puppet.com/docs/puppet/6/install_agents#adding_executables_to_your_path 

