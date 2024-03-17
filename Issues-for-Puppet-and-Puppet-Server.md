## SSL Certificate

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/461ca2ed-aabb-4f12-999b-76973c449a60)
 

                      
![fix and uninstall mgmt server](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/1077fd93-a955-46b9-8796-91c4eaa60ae5)

Strictly following instructions labelled in the Puppet Server Documentation
![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/ba14bb96-99de-4777-b821-b582f61457f5)

also can't get this working currently: `puppetserver ca setup`

## puppet.conf
There appears to be two puppet.conf files, one in `/etc/puppet/puppet.conf` , where the master is, and the other in the `/etc/puppetlabs/puppet/puppet.conf`. The issue is that they're both on the DB server rather than the mgmt.

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/c5305eba-0d2e-44b6-99ff-954b98253b3d)

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/00e15b9c-1644-410d-83c7-2a88f8d319c5)

on the mgmt server:

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/80e49778-7048-4a4b-954e-373ad6374e78)


![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/ee443996-b9f1-494b-999b-ba35685bf734)

Solution to above screenshot: `sudo apt remove --purge puppet-master`

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/28bbdd90-2080-4c28-8c7e-c757ead339fe)





User this command to get rid of puppet and puppetserver

```sudo apt-get purge puppet-agent puppetserver```

puppetserver ca list gave this

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/104882397/50ecf0e0-69fe-4c7e-b587-8984bbe77a9e)


So I used this command

```sudo cp /etc/puppetlabs/puppet/ssl/certs/mgmt-c.njusv4n2ftievljhy1xwugac1h.px.internal.cloudapp.net.pem /home/group-c/.puppetlabs/etc/puppet/ssl/certs/```


Then is gave this

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/104882397/e8db40f9-1ba0-4c60-a7dd-0e6b26e78a9e)


Used this command

```sudo cp /etc/puppetlabs/puppet/ssl/private_keys/mgmt-c.njusv4n2ftievljhy1xwugac1h.px.internal.cloudapp.net.pem /home/group-c/.puppetlabs/etc/puppet/ssl/private_keys/```


Then it gave this

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/104882397/a563b8c5-7fa0-4588-87b3-9a5fffd5fe53)


SO used these commands

```sudo chown group-c: /home/group-c/.puppetlabs/etc/puppet/ssl/private_keys/mgmt-c.njusv4n2ftievljhy1xwugac1h.px.internal.cloudapp.net.pem```


```sudo chmod 400 /home/group-c/.puppetlabs/etc/puppet/ssl/private_keys/mgmt-c.njusv4n2ftievljhy1xwugac1h.px.internal.cloudapp.net.pem```

Which led to this

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/104882397/b29cb25d-3eef-403f-9954-a1cb565858ae)




The site.pp was in the wrong folder it needed to be in etc/puppetlabs/code/environments/production/manifests/

It was instead in etc/puppet/code/environments/production/manifests/


## Solution that works!

- Add namespaces to the classes in `init.pp`

```
class ntp_service {
  # Include the classes with separate names to avoid conflicts
  class { 'ntp_service::install': }
  class { 'ntp_service::config': }
  class { 'ntp_service::service': }
}

# Define the classes with separate names within the ntp_service module
class ntp_service::install {
  package { 'ntp':
    ensure => present,
  }
}

class ntp_service::config {
  if $hostname == 'mgmt-c' {
    $restrict = "restrict 10.25.0.0 mask 255.255.0.0 nomodify notrap"
    $server = "server 127.127.1.0"
    $fudge = "127.127.1.0 stratum 10"
  } else {
    $restrict = ''
    $server = "server mgmt-c.foo.org.nz prefer"
    $fudge = ''
  }

  file { '/etc/ntp.conf':
    ensure => present,
    owner => 'root',
    group => 'root',
    mode => '0444',
    content => template("ntp_service/ntp.conf.erb"),
  }
}

class ntp_service::service {
  service { 'ntp':
    ensure => running,
    enable => true,
  }
}

```

Outputs this:

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/e0d8e3dd-c2f0-445e-afe0-aaeb52eed103)

