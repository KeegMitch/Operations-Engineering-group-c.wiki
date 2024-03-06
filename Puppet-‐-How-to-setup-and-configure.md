# Set up puppetmaster on the management server

1. Install puppetmaster: `sudo apt-get install puppetmaster`

2. To configure your hostname, you need to edit the puppet config file, use the command: `sudo vim /etc/puppetlabs/puppet/puppet.conf`

3. Change the _`certname`_ part in the main section to this:

```
[main]
certname=mgmt-c.foo.org.nz
```
4. Create this directory: `mkdir /etc/puppet/code/environments/production/manifests/`
5. Go inside that directory above and create the file `site.pp`
6. Restart puppetmaster with the command, `sudo systemctl restart puppetserver`



# Install and connect an agent
