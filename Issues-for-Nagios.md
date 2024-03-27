# Problems 
Attempting different service.pp codes

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/104882397/046275e4-0f95-4668-adf7-6e54bbb55446)






From what i can tell it might be a problem with the difference between nagios and nagios3 because of this
![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/104882397/8ea63910-764a-4454-905a-98b9a5b9e2c0)




Latest error.


![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/104882397/45cfb365-4910-4572-9e16-a6da1b853b1f)


This is the current service.pp

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/104882397/82ebbce8-9031-4ea1-b074-04653a35068a)

This is the current config.pp

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/104882397/e72fada7-fab4-4da2-8bbd-bf790794ee74)



### Current config is messing up the puppet agent, now the service isn't running:

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/7a11962b-6003-44b4-8085-dba3ae9d4486)


## Problem with config.pp in how it's creating ppt_hosts.cfg

Code being used is from the [Nagios Puppet Module](https://github.com/KeegMitch/Operations-Engineering-group-c/wiki/Nagios-Configuration-with-Puppet#setting-up-a-nagios-module) page.

Error when testing the puppet agent:

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/620e67b2-12e6-49e2-8f3e-888d535c9530)

It does appear to create the file, but it appears to be complaining about the syntax?

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/370c5cb3-6723-4c2e-8816-19ee5d289c08)


Update, I got rid of just the host_alias part of the config.pp code and now it comes up with this error:

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/2574bcfe-757f-4e0f-9811-5e93873a0d9e)

Now trying a different approach to the nagios_host resource type by figuring out how to implement nagios_core stuff into Puppet version 6.2, as the resource types moved there , source: https://forge.puppet.com/modules/puppetlabs/nagios_core/reference#nagios_host 
# Solutions attempted


This is in regard to the `service.pp` file:

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/50239842-78ca-432a-84be-15d98891362e)

Looks like the system nagios3 is running? `sudo systemctl status nagios3`

Fixed the service name in `service.pp`:

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/d7502206-9d27-4398-a403-072c4d57121e)

Now we're not getting that error

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/1fb29503-4ef4-4e25-ad1d-7b128e4eb940)


Testing the config.pp stage

Added this:

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/f82bf7f5-861e-43ad-bfd5-ce203da0e106)

Got this error, which relates to the exec code:

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/c61c5705-9236-4e0b-becd-eff0e4468152)

Changed it to this code:

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/84ea56b3-9eba-4a3c-953d-78cd92468094)


Error:

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/448d5813-5970-4c91-8d43-c9ab013e3fd2)


Modified the code to just using the -c flag :

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/3cbe67b7-9248-460f-8d01-a154b729b263)


Now I get this when testing it:

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/bfcb80ce-e959-4119-b905-f26ddacdd521)

I got rid of the files part of the path here:

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/cee93c0f-247e-4185-986e-f6dd7d28e41a)


Now I get no errors:

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/d5c73079-e6b3-43d0-82fc-ab052c853de3)


Setting up nagios host:

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/f04468ff-2988-47d1-9e22-c2eaa58c2964)


I get this error:

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/e9eb29ea-27d8-4197-95f1-34e611c55bc3)

### Resolving the nagios_hosts error

Create a template in the templates folder (this di not work):

`sudo touch ppt_hosts.cfg.erb`

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/09112e4e-8b58-4b2f-b22c-730b9b023c96)

add this code:

```
define host {
  host_name  <%= @hostname %>
  alias       <%= @alias %>
  check_period  <%= @check_period %>
  max_check_attempts <%= @max_check_attempts %>
  check_command  <%= @check_command %>
  notification_interval <%= @notification_interval %>
  notification_period <%= @notification_period %>
  notification_options <%= @notification_options %>
  mode      <%= @mode %>
}

```

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/d91e0bd1-0142-44cd-8242-b3a7b993db16)

```
template { "/etc/nagios3/conf.d/ppt_hosts.cfg":
  source => "templates/ppt_hosts.cfg.erb",
  owner  => "nagios",
  group  => "nagios",
  mode   => "0444",
  variables => {
    hostname       => "db-c.foo.org.nz",
    alias           => "db",
    check_period   => "24x7",
    max_check_attempts => 3,
    check_command  => "check-host-alive",
    notification_interval => 30,
    notification_period => "24x7",
    notification_options => "d,u,r",
  }
}

```


![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/270f73b3-63b5-46d3-836d-5e7e935a559b)



This solution below worked:

including this code in the config.pp for nagios host:

```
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
  ) {
    file { "/etc/nagios3/conf.d/ppt_hosts.cfg":
      ensure  => present,
      content => "
define host {
  use                     linux-server
  host_name               ${title}
  alias                   ${host_alias}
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
```




Testing:

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/88bf2684-3140-4953-82b0-64b107341c9f)




### Issues with login to Nagios web server

With the current confg.pp file, There is most likely an issue with how the htpasswd is configured. 

At this stage we can connect to the nagios web server, but it prompts a login, however the login for nagiosadmin doesnt work even when trying to change the password:

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/9e2acfb2-24a6-43a1-90b2-1d45dc95974c)

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/c283268d-9fb4-4138-a0d1-cfda57f76164)


The issue looks like it's to do with when testing the puppet agent, it doesn't prompt for a password when i use the specific command from the lab, so it's to do with the htpasswd file

##  Adding to the config to address config error

adding this to config.pp

```
# Ensure the resource.cfg file exists
  file { '/etc/nagios3/resource.cfg':
    ensure  => present,
    content => '',  # You can leave it empty or add specific configurations if needed
    mode    => '0644',
    require => Class['nagios::install'],
    notify  => Class['nagios::service'],
  }

  # Ensure the commands.cfg file exists
  file { '/etc/nagios3/commands.cfg':
    ensure  => present,
    content => '',  # You can leave it empty or add specific configurations if needed
    mode    => '0644',
    require => Class['nagios::install'],
    notify  => Class['nagios::service'],
  }

```


changed the target path at the end to this:

```
nagios::config::nagios_host { "db-c.foo.org.nz":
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

Now getting this error:

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/2a53e0ec-d4c7-40e0-96e5-3ee943bc0974)

Removing some problematic files that were created with the config.pp file:

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/521baa74-b471-4646-8d83-f217ac982129)


Current error:

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/0e23e215-195b-49be-b000-7ebe22baa6eb)

At this point I know it's the config.pp code, but I cannot pinpoint without making more errors


Attempt to add define service to config.pp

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

# File resource to manage usernames and passwords (causing problems)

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

class nagios::services {
# Define the service for NTP outside the class
define service {
  use                     generic-service
  host_name               db-c.foo.org.nz
  service_description     NTP
  check_command           check_ntp_time!-H
  max_check_attempts      3
  check_interval          5
  retry_interval          1
  check_period            "24x7"
  notification_interval   30
  notification_period     "24x7"
  notification_options    "w,u,c,r"
}
}
```


Have been getting theses errors from it.

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/104882397/f8fb0e31-fd42-4d5a-b1b5-db3b43cf2838)


Updated service 


```


  # Define the nagios_service resource to monitor services
  define nagios_service (
    $host_name,
    $service_description,
    $check_command,
    $max_check_attempts,
    $check_interval,
    $retry_interval,
    $check_period,
    $notification_interval,
    $notification_period,
    $notification_options,
    $mode,
    $prefix = "ppt_"
  ) {
    file { "/etc/nagios3/conf.d/${prefix}services.cfg":
      ensure  => present,
      content => "
define service {
  use                     generic-service
  host_name               ${host_name}
  service_description     ${service_description}
  check_command           ${check_command}
  max_check_attempts      ${max_check_attempts}
  check_interval          ${check_interval}
  retry_interval          ${retry_interval}
  check_period            ${check_period}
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

  # Use the custom nagios_service resource type to define Nagios services
  nagios_service { "ntp-check":
    host_name               => "db-c.foo.org.nz",
    service_description     => "NTP",
    check_command           => "check_ntp_time!-H",
    max_check_attempts      => 3,
    check_interval          => 5,
    retry_interval          => 1,
    check_period            => "24x7",
    notification_interval   => 30,
    notification_period     => "24x7",
    notification_options    => "w,u,c,r",
    mode                    => "0444",
  }


class nagios::services {
}
```



![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/104882397/4a7bba17-b9ce-4ae6-a90f-735b1a922a41)
