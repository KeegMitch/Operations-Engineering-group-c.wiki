# Module setup

1. Create a module structure within the `/etc/puppetlabs/code/modules` directory on the `mgmt` server. Use `sudo mkdir` when creating the directories.

```
ntp_service
ntp_service/manifests
ntp_service/files
ntp_service/templates
```
![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/384cf43d-38cb-46d1-b57b-0096902e1aa8)


2. Create an init.pp file in the `ntp_service/manifests` directory using: `sudo vim init.pp`

# Module manifest

1. Inside the `init.pp` file, put in the following code: 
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
if $hostname == "mgmt-c" {
$restrict = "restrict 10.25.0.0 mask 255.255.0.0 nomodify notrap"
$server = "server 127.127.1.0"
$fudge = "127.127.1.0 stratum 10"
} else {
$restrict = ""
$server = "server mgmt-c.foo.org.nz prefer"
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

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/6bf8a6cb-646b-4f79-af11-b64922efc55b)



# Template files

1. Retrieve the ntp.conf.erb file from the [OE2 GitHub repository](https://github.com/OlayinkaOP/OE2.git)

`git clone https://github.com/OlayinkaOP/OE2.git `

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/dbb4af7b-ac10-428b-9ab7-9dfc02d87775)

2. Copy it into the templates subdirectory of the ntp module. Do this command inside the repo directory: `sudo cp ntp.conf.erb /etc/puppetlabs/code/modules/ntp_service/templates/`
3. Check that the `ntp.conf.erb` file is there

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/1b682824-8a31-4880-88e3-e0ee7cf8f698)

4. Replace the @ in restrict, server, and fudge with the $ variable by either using the vim/nano editor or you can use this command inside the directory that we copied the ntp config in: `/etc/puppetlabs/code/modules/ntp_service/templates` 

```
sudo sed -i 's|<%= @restrict %>|<%= $restrict %>|
        s|<%= @server %>|<%= $server %>|
        s|<%= @fudge %>|<%= $fudge %>|' ntp.conf.erb
		
```
![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/874ad0f6-3db1-4853-8bc9-a7f7f4d6b223)

The sed command used above achieves this:

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/cb365479-359d-4ed5-a317-5bb074e9e5f4)

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/343fc75c-1866-4103-9a7f-879be8d527c9)


# Applying the module

1. Add one line to the end of the `site.pp` file,which is located in this path: `/etc/puppetlabs/code/environments/production/manifests/site.pp` , `include ntp_service`

2. Run the puppet agent (lab says we should alias it): `sudo /opt/puppetlabs/puppet/bin/puppet agent --server=mgmt-c --no-daemonize --verbose --onetime`

the alias to this is `connect_puppet_agent`

the alias `test_puppet_agent` is for this command: `sudo /opt/puppetlabs/puppet/bin/puppet agent --test`

# Notify the User