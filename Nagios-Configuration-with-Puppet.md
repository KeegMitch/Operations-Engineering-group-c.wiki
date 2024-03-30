# What does Nagios do in the context of our 4 servers?

Nagios is a tool that monitors multiple servers, and network services like HTTP, HTTPS, SSH, and many other protocols. It also monitors things like disk usage, CPU load, which users are logged in, running processes/systems and RAM/memory usage.

When Nagios detects a problem, it sends out alerts for system administrators to promptly fix any critical errors in our servers that arise before they escalate into bigger problems. 

**Note:** To access the puppet modules directory, I have now added an alias called `puppet_modules` , which directs us to the directory where we configure our own modules


# Setting up a Nagios Module


1. Create a Module structure in the `/etc/puppetlabs/code/modules`  directory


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
        package{ "nagios3":
        ensure=>present,
        }
        package { "apache2-utils":
                ensure => present,
        }
        user { "nagios":
        ensure => present,
        }
        group { "nagios":
        ensure => present,
        }
}

```
B. Service


The Service class should enable the nagios3 service and make sure that it is running. When running the service should be reachable by its web interface at "http://<your server ip>/nagios3" in a web browser



```
class nagios::service {
  service { "nagios3":
    ensure     => running,
    hasstatus  => true,
    hasrestart => true,
    enable     => true,
    require    => Class["nagios::config"],
    #subscribe  => File['/etc/nagios3/nagios.cfg'],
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

# manually do this step first! 
# sudo htpasswd  -c  /etc/puppetlabs/code/modules/nagios/files/htpasswd.users nagiosadmin

  file { "/etc/nagios3/htpasswd.users":
    ensure  => present,
    source  => "puppet:///modules/nagios/htpasswd.users",
    mode    => "0600",
    owner   => "nagios",
    group   => "nagios",
    require => Exec["create-htpasswd"],
    notify  => Class["nagios::service"],
  }


# File resource that ensures the /etc/nagios3/conf.d directory is present, sets its group ownership to puppet, and its mode to 0775

file { "/etc/nagios3/conf.d":
    ensure  => directory,
    mode    => "0775",
    owner   => "root",
    group   => "puppet",
    require => Class["nagios::install"],
  }

# Define the nagios_host resource to monitor the status of the database server
  define nagios_host (
    $target,
    $host_alias,
    $check_period,
    $max_check_attempts,
    $check_command,
    $notification_interval,
    $notification_period,
    $notification_options,
    $mode,
    $prefix = "ppt_"
  ) {
    file { "/etc/nagios3/conf.d/${prefix}hosts.cfg":
      ensure  => present,
      content => "
define host {
  host_name               ${title}
  host_alias              ${host_alias}
  address                 ${target}
  check_period            ${check_period}
  max_check_attempts      ${max_check_attempts}
  check_command           ${check_command}
  notification_interval   ${notification_interval}
  notification_period     ${notification_period}
  notification_options    ${notification_options}
}
",
      mode    => $mode,
      require => File['/etc/nagios3/conf.d'],
    }
  }

  # Use the custom nagios_host resource type to define the Nagios host
  nagios::config::nagios_host { "db-c.foo.org.nz":
    target                => "db-c.foo.org.nz",
    host_alias            => "db",
    check_period          => "24x7",
    max_check_attempts    => 3,
    check_command         => "check-host-alive",
    notification_interval => 30,
    notification_period   => "24x7",
    notification_options  => "d,u,r",
    mode                  => "0444",
  }
  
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


Screenshot for when adding the nagios host part:

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/1e2ca878-4142-42f4-9785-df764d5b0256)


# Connecting to the Nagios web server

### In the OP network
Using the public IP address of the management server with `/nagios3` at the end of our url, in our case it's this url: `http://20.191.245.182/nagios3`


## Outside of the OP network

1. Go to the remote OP web server: `remote.op.ac.nz`

2. Login using your OP username and OP password

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/10038f4e-1db8-4bd4-8774-3f3a9f049a0e)

3. Click Google Chrome on the page, it'll download an RDP file

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/8bf771d8-6753-4db5-9a64-a9afc6463a11)

4. Click on the RDP file that was downloaded

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/1bafdc30-e350-475b-b9b6-8feb21ec3149)


5. This window will pop up, click connect and you'll be prompted a login

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/1c84078d-b38a-49f6-8103-8f837d9d52ea)

6. Enter your OP credentials, the password is the same as your usual OP login.
Note the instructions from [here](https://prod-service.microsoftcrmportals.com/knowledgebase/article/KA-01380/en-nz#PC)

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/0e27b3b5-1d91-4b5c-aa64-9885f25d83fa)

7. A Chrome window should pop up. From here login as nagiosadmin with the password you manually set up for nagios. Sign in with `http://<your-mgmt-ip>/nagios3` 

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/0a784ff8-f776-44c3-8147-ceca13459d13)


![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/217ff814-16f3-48e2-aaec-be3265cb7ed1)


