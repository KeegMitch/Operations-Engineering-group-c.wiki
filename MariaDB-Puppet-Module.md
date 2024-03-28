# Module Setup

1. Create module structure in `/etc/puppetlabs/code/modules` directory in your `mgmt` server:

```
mariadb
mariadb/files/50-server.cnf
mariadb/manifests/init.pp
mariadb/manifests/install.pp
mariadb/manifests/config.pp
mariadb/manifests/service.pp
mariadb/templates

```


To get a copy of the `50-server.cnf` file, go to the [OE2 repository](https://github.com/OlayinkaOP/OE2.git)


![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/104882397/fd4d8962-078b-45e9-9131-ce4908b969ae)


Structure should look like this:

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/104882397/417c481a-f2dc-4d9c-83ab-eb8114d52183)

# Create a MariaDB install class

1. Inside your `install.pp` file, put in the following code:

```
class mariadb::install {
  package { "mariadb-server":
    ensure => present,
    require => User["mysql"],
  }

  user { "mysql":
    ensure  => present,
    comment => "MariaDB user",
    gid     => "mysql",
    shell   => "/bin/false",
    require => Group["mysql"],
  }

  group { "mysql":
    ensure => present,
  }
}

```

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/104882397/5bb858d2-2838-4841-b7b2-59589afb7a63)



# Create a MariaDB config class

1. Inside your `config.pp` file, put in the following code:

```
class mariadb::config {
  file { "/etc/mysql/mariadb.conf.d/50-server.cnf":
    ensure  => present,
    source  => "puppet:///modules/mariadb/50-server.cnf",
    mode    => "0444",
    owner   => "root",
    group   => "root",
    require => Class["mariadb::install"],
    notify  => Class["mariadb::service"],
  }
}

```

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/104882397/c632f99a-7a94-41a8-8814-bd9abd032be9)



# Create a MariaDB service class

1. Inside `service.pp` put in the following code:

```
class mariadb::service {
  service { "mysql":
    ensure     => running,
    hasstatus  => true,
    hasrestart => true,
    enable     => true,
    require    => Class["mariadb::config"],
  }
}
```

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/104882397/205947de-7c97-41f9-ad04-6fd3c8daca0c)



# Combine the classes in `init.pp` and Apply to DB server

1. Add this to the init.pp file inside the module:

```
class mariadb {
  include mariadb::install, mariadb::config, mariadb::service
}
```
![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/1d4dd476-399b-434c-ae1c-76bf8e8c653a)

2. Add the module to the `site.pp` file:

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/104882397/6089e4de-4c85-4af0-b8c9-1955baa6dcde)

3. Test and connect the puppet agent using our alias, `connect_puppet_agent` inside the `db` server

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/104882397/61a90798-3e5f-4868-8f58-3851baa956b4)

**Note:** in this screenshot the command used here has the alias `connect_puppet_agent`

**Note:** To access the puppet modules directory, I have now added an alias called `puppet_modules` , which directs us to the directory where we configure our own modules