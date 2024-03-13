# Module setup

1. Create a module structure within the `/etc/puppetlabs/code/modules` (which is the default module directory) directory on the `mgmt` server. Use `sudo mkdir` when creating the directories.

```
ntp_service
ntp_service/manifests
ntp_service/files
ntp_service/templates
```
2. Create an init.pp file in the `ntp_service/manifests` directory using: `sudo vim init.pp`

# Module manifest

# Template files

# Applying the module

# Notify the User