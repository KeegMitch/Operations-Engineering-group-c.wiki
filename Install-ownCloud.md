# Add the ownCloud server package to your host repository

`echo 'deb https://download.opensuse.org/repositories/isv:/ownCloud:/server:/10.14.0/Ubuntu_20.04/ /' | sudo tee /etc/apt/sources.list.d/isv:ownCloud:server:10.14.0.list`

`sudo curl -fsSL https://download.opensuse.org/repositories/isv:ownCloud:server:10.14.0/Ubuntu_20.04/Release.key | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/isv_ownCloud_server_10.14.0.gpg >/dev/null`

```
sudo apt update
sudo apt install owncloud-complete-files
```

# Create Puppet module to handle ownCloud

Create owncloud module on the `mgmt` server

```
sudo mkdir /etc/puppetlabs/code/modules/owncloud
cd /etc/puppetlabs/code/modules/owncloud
sudo mkdir /etc/puppetlabs/code/modules/owncloud/manifests

# create these files: 

sudo touch owncloud/manifests/init.pp
sudo touch owncloud/manifests/install.pp
sudo touch owncloud/manifests/dbconfig.pp
sudo touch owncloud/manifests/apache.pp

```
- Inside the init.pp file should be this:

```

class owncloud {
  include owncloud::install,owncloud::apache,owncloud::dbconfig
}

```
- Add this into `install.pp`:

```
class owncloud::install {

  # Install Owncloud package(s)
  package { 'owncloud-complete-files' :
    ensure => present,
  }

}

```


- Add the owncloud module into the app node on `site.pp`

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/040e25bf-087d-41f2-8d8b-c0bd7b6a5ac5)



# Configure Apache




# Configure the database
