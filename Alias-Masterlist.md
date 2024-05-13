Guide to creating aliases [here](https://github.com/KeegMitch/Operations-Engineering-group-c/wiki/Aliases:-Guide-to-creating)

## Management server

```
# Alias for connecting Puppet agent to the Puppet master
alias connect_puppet_agent='sudo /opt/puppetlabs/puppet/bin/puppet agent --server=mgmt-c --no-daemonize --verbose --onetime'

# Alias for testing Puppet agent
alias test_puppet_agent='sudo /opt/puppetlabs/puppet/bin/puppet agent --test'

alias puppet_modules='cd /etc/puppetlabs/code/modules'
alias site_pp='sudo vim /etc/puppetlabs/code/environments/production/manifests/site.pp'

# Services

alias restart_apache='sudo systemctl restart apache2'
alias start_apache='sudo systemctl start apache2'
alias stop_apache='sudo systemctl stop apache2'
alias is_apache_running='sudo systemctl status apache2'

alias restart_puppet='sudo systemctl restart puppet'
alias start_puppet='sudo systemctl start puppet'
alias stop_puppet='sudo systemctl stop puppet'
alias is_puppet_running='sudo systemctl status puppet'

alias restart_puppetserver='sudo systemctl restart puppetserver'
alias start_puppetserver='sudo systemctl start puppetserver'
alias stop_puppetserver='sudo systemctl stop puppetserver'
alias is_puppetserver_running='sudo systemctl status puppetserver'

alias restart_nagios='sudo systemctl restart nagios3'
alias start_nagios='sudo systemctl start nagios3'
alias stop_nagios='sudo systemctl stop nagios3'
alias is_nagios_running='sudo systemctl status nagios3'

alias restart_nrpe='sudo systemctl restart nagios-nrpe-server'
alias start_nrpe='sudo systemctl start nagios-nrpe-server'
alias stop_nrpe='sudo systemctl stop nagios-nrpe-server'
alias is_nrpe_running='sudo systemctl status nagios-nrpe-server'

alias restart_cron='sudo systemctl restart cron'
alias start_cron='sudo systemctl start cron'
alias stop_cron='sudo systemctl stop cron'
alias is_cron_running='sudo systemctl status cron'

```



## Database server

```
# Alias for connecting Puppet agent to the Puppet master
alias connect_puppet_agent='sudo /opt/puppetlabs/puppet/bin/puppet agent --server=mgmt-c --no-daemonize --verbose --onetime'

# Alias for testing Puppet agent
alias test_puppet_agent='sudo /opt/puppetlabs/puppet/bin/puppet agent --test'

# Services

alias restart_puppet='sudo systemctl restart puppet'
alias start_puppet='sudo systemctl start puppet'
alias stop_puppet='sudo systemctl stop puppet'
alias is_puppet_running='sudo systemctl status puppet'

alias restart_nrpe='sudo systemctl restart nagios-nrpe-server'
alias start_nrpe='sudo systemctl start nagios-nrpe-server'
alias stop_nrpe='sudo systemctl stop nagios-nrpe-server'
alias is_nrpe_running='sudo systemctl status nagios-nrpe-server'

alias restart_mariadb='sudo systemctl restart mariadb'
alias start_mariadb='sudo systemctl start mariadb'
alias stop_mariadb='sudo systemctl stop mariadb'
alias is_mariadb_running='sudo systemctl status mariadb'

```


## App server

```
# Alias for connecting Puppet agent to the Puppet master
alias connect_puppet_agent='sudo /opt/puppetlabs/puppet/bin/puppet agent --server=mgmt-c --no-daemonize --verbose --onetime'

# Alias for testing Puppet agent
alias test_puppet_agent='sudo /opt/puppetlabs/puppet/bin/puppet agent --test'

# Services

alias restart_apache='sudo systemctl restart apache2'
alias start_apache='sudo systemctl start apache2'
alias stop_apache='sudo systemctl stop apache2'
alias is_apache_running='sudo systemctl status apache2'

alias restart_puppet='sudo systemctl restart puppet'
alias start_puppet='sudo systemctl start puppet'
alias stop_puppet='sudo systemctl stop puppet'
alias is_puppet_running='sudo systemctl status puppet'

alias restart_nrpe='sudo systemctl restart nagios-nrpe-server'
alias start_nrpe='sudo systemctl start nagios-nrpe-server'
alias stop_nrpe='sudo systemctl stop nagios-nrpe-server'
alias is_nrpe_running='sudo systemctl status nagios-nrpe-server'

alias restart_mysql='sudo systemctl restart mysql'
alias start_mysql='sudo systemctl start mysql'
alias stop_mysql='sudo systemctl stop mysql'
alias is_mysql_running='sudo systemctl status mysql'

```


## Backup server

```
# Alias for connecting Puppet agent to the Puppet master
alias connect_puppet_agent='sudo /opt/puppetlabs/puppet/bin/puppet agent --server=mgmt-c --no-daemonize --verbose --onetime'

# Alias for testing Puppet agent
alias test_puppet_agent='sudo /opt/puppetlabs/puppet/bin/puppet agent --test'

# Services

alias restart_nrpe='sudo systemctl restart nagios-nrpe-server'
alias start_nrpe='sudo systemctl start nagios-nrpe-server'
alias stop_nrpe='sudo systemctl stop nagios-nrpe-server'
alias is_nrpe_running='sudo systemctl status nagios-nrpe-server'

alias restart_puppet='sudo systemctl restart puppet'
alias start_puppet='sudo systemctl start puppet'
alias stop_puppet='sudo systemctl stop puppet'
alias is_puppet_running='sudo systemctl status puppet'


```