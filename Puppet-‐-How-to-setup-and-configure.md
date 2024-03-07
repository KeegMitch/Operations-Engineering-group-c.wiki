# Set up puppetmaster on the management server

**Note:** The Puppet version we used in this example is 6.28.0

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/88f6a9c0-c87c-4aba-8338-eddb3ff352ee)


The puppetserver version used here is 6.20.0

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/c92b5d2a-0888-4cdc-8882-e0fa53f20551)

**Make sure any version of puppet that exists is uninstalled and removed as it will conflict any version you're using.**
 If you need to do this , use this command: ```sudo apt remove puppet```, you may need to do `sudo apt autoremove` as well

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

4. Export the path of puppetserver to access the puppet.conf: `export PATH=/opt/puppetlabs/bin:$PATH`, puppet.conf is found at `/etc/puppetlabs/puppet`

5. Before you do the next step, go to `sudo vim /etc/hosts`, and add the private ip address of the mgmt server (on the mgmt server itself) and the new dns name:  

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/fa9d6a01-5a99-4243-971a-fbf26d2ca46e)


Restart the puppetserver: `sudo systemctl restart puppetserver`

Test this connection by using the telnet command: `telnet puppet 8140`, if successful it should have this output:

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/ec59afe7-1db6-4f3a-9593-d76497cc0c4f)


6. Edit the puppet.conf file in the directory above, Change the _`certname`_ part in the the end of the puppet.conf to this:

```
[main]
certname=mgmt-c.foo.org.nz
```
![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/bbaaa890-45fa-483b-bace-46c134db058d)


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

1. Download and install the puppet agent using the following commands:
```bash
$ wget https://apt.puppetlabs.com/puppet6-release-bionic.deb
$ sudo dpkg -i puppet6-release-bionic.deb
$ sudo apt update

$ sudo apt-get install puppet-agent
$ export PATH=/opt/puppetlabs/bin:$PATH
$ sudo systemctl start puppet

```
![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/01ab8b84-b41c-44a3-a1a7-482421d1a196)

- Start the puppet agent: `sudo /opt/puppetlabs/bin/puppet resource service puppet ensure=running enable=true`

2. To connect the puppet agent, first configure your environment PATH to access the puppet commands

`source /etc/profile.d/puppet-agent.sh`


3. Configure the puppet agent server using this command: `sudo nano /etc/puppetlabs/puppet/puppet.conf` (you can't use vim on the db server as it's uninstalled)

4. In the nano editor, add this to the end of the file:

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/c8045014-e3d7-4755-8944-9e013691232a)

5. Restart the puppet server: `sudo systemctl restart puppet`
6. Before checking the connection, go into the hosts file on the db server and enter the private ip address and the new dns hostname using the nano editor: `sudo nano /etc/hosts`

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/e4aa1be2-8446-4d80-8b57-1412bc05f9ea)

Restart the puppet agent: `sudo systemctl restart puppet`

Test this connection by using the telnet command: `telnet mgmt-c.foo.org.nz 8140`

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/404f6a9b-892a-4aa6-b29d-c6c24138fa63)


7. Check that the connection is successful: `puppet agent --server=mgmt-c.foo.org.nz --no-daemonize --verbose --onetime`

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/55e64436-9fa8-42b4-8730-9b5c5e4ffafe)

8. Now sign the agent certificate from the management server: `sudo /opt/puppetlabs/bin/puppetserver ca sign --certname db-c.njusv4n2ftievljhy1xwugac1h.px.internal.cloudapp.net`, then restart puppetserver

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/265db49e-5ddb-4100-9cc9-e35f356cf6df)

9. `puppet agent --test`

References: https://www.bogotobogo.com/DevOps/Puppet/Puppet6-Install-on-Ubuntu18.0.4.php 

https://www.puppet.com/docs/puppet/6/install_agents#adding_executables_to_your_path 
