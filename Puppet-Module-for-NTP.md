# Module setup

1. Create a module structure within the `/etc/puppetlabs/code/modules` (which is the default module directory) directory on the `mgmt` server. Use `sudo mkdir` when creating the directories.

```
ntp_service
ntp_service/manifests
ntp_service/files
ntp_service/templates
```
2. Create an init.pp file in the `ntp_service/manifests` directory using: `sudo vim init.pp`

# Module manifest

1. Inside the `init.pp` file, put in the following code: `sudo /opt/puppetlabs/puppet/bin/puppet agent --server=mgmt-c --no-daemonize --verbose --onetime`

```
class ntp_service {
include install, config, service
}
class install {
package { "ntp":
ensure => present,
}
}
class config {
if $hostname == "mgmt-x" {
$restrict = "restrict 10.25.0.0 mask 255.255.0.0 nomodify notrap"
$server = "server 127.127.1.0"
$fudge = "127.127.1.0 stratum 10"
} else {
$restrict = ""
$server = "server mgmt-x.foo.org.nz prefer"
$fudge = ""
}
file { "/etc/ntp.conf":
1
ensure => present,
owner => "root",
group => "root",
mode => "0444",
content => template("ntp_service/ntp.conf.erb"),
}
}
class service {
service { "ntp":
ensure => running,
enable => true,
}
}

```



# Template files

# Applying the module

1. Add one line to the end of the `site.pp` file,which is located in this path: `/etc/puppetlabs/code/environments/production/manifests/site.pp` , `include ntp_service`

2. Run the puppet agent (lab says we should alias it): 

# Notify the User