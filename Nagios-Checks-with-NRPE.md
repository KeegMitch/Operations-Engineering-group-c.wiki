Our [Issues](https://github.com/KeegMitch/Operations-Engineering-group-c/wiki/Issues-for-NRPE-setup) page 


# Create new Puppet Module

using this structure by naming module called `nrpe`

```
modules/nrpe/files
modules/nrpe/templates
modules/nrpe/manifests
modules/nrpe/manifests/install.pp
modules/nrpe/manifests/service.pp
modules/nrpe/manifests/config.pp
modules/nrpe/manifests/init.pp

```

# Install NRPE server using install.pp

Code for `install.pp`:

```

```

# Create service.pp to check if NRPE is running

Code for `service.pp`:

```

```

# NRPE server config

Code for `config.pp`:

```

```

# Nagios server config

Code for `config.pp` from **Nagios module** (not nrpe):

```

```

# Apply module to app and backup servers




