# What does Nagios do in the context of our 4 servers?

Nagios is a tool that monitors multiple servers, and network services like HTTP, HTTPS, SSH, and many other protocols. It also monitors things like disk usage, CPU load, which users are logged in, running processes/systems and RAM/memory usage.

When Nagios detects a problem, it sends out alerts for system administrators to promptly fix any critical errors in our servers that arise before they escalate into bigger problems. 


# Setting up a Nagios Module


1. Create a Module structure in the ```etc/puppetlabs/code/modules```  directory


```
modules/nagios/files
modules/nagios/templates
modules/nagios/manifests
modules/nagios/manifests/install.pp
modules/nagios/manifests/service.pp
modules/nagios/manifests/config.pp
modules/nagios/manifests/init.pp
```

Example of structure

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/104882397/f3ff5be7-e638-4dc2-8f94-326cc7d91c76)


2. Create the Classes

A. Install

Should create a nagios group and user. It should also install the nagios3 package.

_Note that there are a lot of prerequisite packages that need to be installed: https://support.nagios.com/kb/article/nagios-core-installing-nagios-core-from-source-96.html#Ubuntu_

```
class nagios::install {
  # Prerequisite packages
  $prerequisite_packages = ['autoconf', 'gcc', 'libc6', 'make', 'wget', 'unzip', 'apache2', 'php', 'libapache2-mod-php7.2', 'libgd-dev']

  # Ensure the Nagios group exists
  group { 'nagios':
    ensure => present,
  }

  # Ensure the Nagios user exists and belongs to the Nagios group
  user { 'nagios':
    ensure  => present,
    gid     => 'nagios',
    require => Group['nagios'],
  }

  # Install prerequisite packages
  package { $prerequisite_packages:
    ensure => installed,
  }

  # Install the Nagios package (nagios3)
  package { 'nagios3':
    ensure => installed,
    require => Package['apache2'],
  }
}
```
B. Service


The Service class should enable the nagios3 service and make sure that it is running. When running the service should be reachable by its web interface at "http://<your server ip>/nagios3" in a web browser



```
class nagios::service {

  # Ensure the Nagios service is enabled and running
  service { 'nagios3':
    ensure => running,
    enable => true,
    require => Class['nagios::install'],
  }

}
```

C. Config



```
class nagios::config {
# File resource that manages the nagios config file
  file { "/etc/nagios3/nagios.cfg":
    ensure  => present,
    source  => "puppet:///modules/nagios/nagios.cfg",
    mode    => "0644",
    require => Class["nagios::install"],
    notify  => Class["nagios::service"],
  }

# File resource to manage usernames and passwords

exec { "create-htpasswd":
    command => "/usr/bin/htpasswd  -c /etc/puppetlabs/code/modules/nagios/files/htpasswd.users nagiosadmin",
    creates => "/etc/puppetlabs/code/modules/nagios/files/htpasswd.users",
    require => Class["nagios::install"],
    notify  => Class["nagios::service"],
    path    => '/bin:/sbin:/usr/bin:/usr/sbin',

  }

  file { "/etc/nagios3/htpasswd.users":
    ensure  => present,
    source  => "puppet:///modules/nagios/htpasswd.users",
    mode    => "0600",
    owner   => "nagios",
    group   => "nagios",
    require => Exec["create-htpasswd"],
    notify  => Class["nagios::service"],
  }


# File resource that ensures the /etc/nagios3/conf.d directory is present,
# sets its group ownership to puppet, and its mode to 0775
# File resource that ensures the /etc/nagios3/conf.d directory is present,
# sets its group ownership to puppet, and its mode to 0775

file { "/etc/nagios3/conf.d":
    ensure  => directory,
    mode    => "0775",
    owner   => "root",
    group   => "puppet",
    require => Class["nagios::install"],
  }


```

2. Add the classes to `init.pp`

```
class nagios {
  include nagios::install, nagios::service, nagios::config
}
```
3. Add the module to the `site.pp` file


# Apply the Nagios Module

Only on `mgmt` server

1. First test with the nagios install class:


![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/104882397/455c438f-5f79-494a-b4a0-89b11e40714f)

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/104882397/6ccd4341-078b-4dc2-a843-eefc2de9e1f5)


2. Testing the config.pp

Screenshot is when adding the htpasswd and conf.d files


![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/b4c16cae-6203-4856-b648-ac4d86a55a61)




