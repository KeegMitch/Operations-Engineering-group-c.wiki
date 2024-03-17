# Module Setup

1. Create module structure in `/etc/puppetlabs/code/modules` directory:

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

# Create a MariaDB config class

# Create a MariaDB service class

# Combine the classes in `init.pp` and Apply to DB server

