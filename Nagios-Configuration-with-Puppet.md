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

  # Define Apache virtual host for Nagios web interface and allow port 80, HTTP protocol, in firewall
  $public_ip = '13.75.139.159'
  
  file { '/etc/apache2/sites-available/nagios.conf':
    ensure  => present,
    content => "Listen 80\n"
               "<VirtualHost *:80>\n"
               "  ServerName ${public_ip}\n"
               "  Alias /nagios3 /usr/share/nagios3/htdocs\n\n"
               "  <Directory /usr/share/nagios3/htdocs>\n"
               "    Options +ExecCGI\n"
               "    AllowOverride None\n"
               "    Require all granted\n"
               "  </Directory>\n"
               "</VirtualHost>\n",
    require => Package['apache2'],
    notify  => Service['apache2'],
  }

  # Ensure that firewall allows incoming traffic on port 80, for HTTP
  package { 'ufw':
    ensure => installed,
  }
  
  exec { 'allow_port_80':
    command => 'ufw allow 80',
    unless  => 'ufw status | grep "80/tcp"',
    require => Package['ufw'],
  }
}
```

C. Config



```
Placeholder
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





