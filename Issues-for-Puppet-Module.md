# Issues we've faced

1. Permission errors with the sudo module (**solved**: see Puppet module page)


2. On the NTP module, when testing it comes up with this error: 

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/c8ed3473-1e91-4cb2-8026-7aa94d547b6b)

Giving me this error: `Error: Could not retrieve catalog from remote server: Error 500 on SERVER: Server Error: Language validation logged 3 errors. Giving up (file: /etc/puppetlabs/code/modules/ntp_service/manifests/init.pp) on node mgmt-c.foo.org.nz`

3. When notifying the user it wrongly outputs that NTP is not running when it is running:

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/6e3928c3-22e7-4b08-873e-f31a0eacf229)

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/3d43ceea-1c80-41dc-8cfb-f390b0a9752e)


# Potential Solutions (at least tried ones, none have worked so far)


- Changed permissions for the sudo module


changing the place of code in the ntp.conf.erb (didn't work)

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/8b7f6e63-826b-4e43-9eaa-90cef02073f9)

Changed permissions for the NTP module template (didn't work)

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/2992959d-3194-45ec-a796-1e85851023a6)

tried puppet parser validate (which checks any syntax errors) for init.pp:

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/d1521a42-5bda-4a9f-9025-6ceda23958a7)

`puppet parser validate ntp.conf.erb`

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/9ea522f5-0e8a-448d-84be-496bb22d8400)

Trying the puppet-lint package to figure out if there are indentation errors on init.pp:

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/20239033-dd95-4341-b070-411af830e28b)


Reference: https://www.puppet.com/docs/puppet/5.5/man/parser


editing the erb file:

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/1f598c65-72db-4e97-831d-09409e145adf)

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/bf0c6d15-2ed9-482c-abe7-b545af3f4cf7)


changing indentation to the init.pp to be consistent with the lab:

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/4b3586e4-eae6-4e85-9342-cc5ce2e6e0a1)

## Solution that works!


Use This command to get error messages


```sudo less /var/log/puppetlabs/puppetserver/puppetserver.log```


![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/104882397/cd66b45d-d824-498a-8fe9-d2cebc746cb6)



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

## Solving the NTP is not running error

So the NTP is running but the puppet code is not translating it:

Used the following commands:

- `/usr/sbin/service ntp status`
- `systemctl is-active ntp`

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/6bcfc1a2-9bc9-41ab-9c28-c72b111b1444)

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/d53eb359-8fdb-4ab5-8588-59f0f2e7a444)

This worked:

Changed the notify class code to this:

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/0484db53-02ae-464a-8f51-b745cc112b4d)

Now it runs
![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/d6801912-e487-473f-bfe6-53062f32b6c8)




