# Create hosts

1. Manually install this package: `sudo puppet module install --modulepath /opt/puppetlabs/puppet/modules puppetlabs-nagios_core`

Currently having [issues](https://github.com/KeegMitch/Operations-Engineering-group-c/wiki/Issues-for-Lab-5.2) 


2. Include the Nagios Puppet module in site.pp inside the mgmt node : `include nagios_core`

```
node 'mgmt-c.foo.org.nz' {
include sudo
include ntp_service
include nagios
include nagios_core
package { 'vim': ensure => present }
}

```


3. Include it inside your init.pp within the nagios/manifests:

```
class nagios {
  include nagios::install, nagios::config, nagios::service, puppetlabs::nagios_core

}

```

4. Add this to the end of the config.pp file:

```
nagios_host { "db-c.foo.org.nz":
    target                => "/etc/nagios3/conf.d/ppt_hosts.cfg",
    alias                 => "db",
    check_period          => "24x7",
    max_check_attempts    => 3,
    check_command         => "check-host-alive",
    notification_interval => 30,
    notification_period   => "24x7",
    notification_options  => "d,u,r",
    mode                  => "0444",
 }

```

# Host groups

1. Similar to the first step once everything is installed and configured properly, add this to `config.pp`

```
nagios_hostgroup {"my-ssh-servers":
target => "/etc/nagios3/conf.d/ppt_hostgroups.cfg",
mode => "0444",
alias => ’My SSH servers’,
members => ’group00db.foo.org.nz, group00app.foo.org.nz, <et al.>’,
}
```


# Services