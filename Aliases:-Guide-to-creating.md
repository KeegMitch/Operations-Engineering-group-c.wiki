[Alias masterlist](https://github.com/KeegMitch/Operations-Engineering-group-c/wiki/Alias-Masterlist)

### Creating a custom alias
To create an alias,

1. `sudo vim ~/.bashrc`
2. Check that it has a condition that it can create a bash_aliases file:

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/3fa24578-6c17-4e1a-ac48-4331dbddf572)

3. Create the bash aliases file: `sudo vim ~/.bash_aliases`

4. Add in your aliases, example is aliases for the puppet agent commands:

```bash
# Alias for connecting Puppet agent to the Puppet master
alias connect_puppet_agent='sudo /opt/puppetlabs/puppet/bin/puppet agent --server=mgmt-c --no-daemonize --verbose --onetime'

# Alias for testing Puppet agent
alias test_puppet_agent='sudo /opt/puppetlabs/puppet/bin/puppet agent --test'
```
4. Apply those changes to use the aliases: `source ~/.bashrc`


### More aliases

```bash
alias puppet_modules='cd /etc/puppetlabs/code/modules'
alias site_pp='sudo vim /etc/puppetlabs/code/environments/production/manifests/site.pp'
alias restart_nagios='sudo systemctl restart nagios3'
alias start_nagios='sudo systemctl start nagios3'
alias stop_nagios='sudo systemctl stop nagios3'
alias is_nagios_running='sudo systemctl status nagios3'
```

