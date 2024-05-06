Make sure you have configured everything [here](https://github.com/KeegMitch/Operations-Engineering-group-c/wiki/Configure-MySQL-and-PHP-for-OwnCloud)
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

- Apply the puppet agent to the `app` server

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/11d4b40f-89b0-47a0-97f8-bd0a5958bda7)


# Configure Apache

- Inside the `apache.pp` file, add this code:

```
class owncloud::apache {

  # Define virtual host for Owncloud
  file { 'owncloud.conf':
    path   => '/etc/apache2/sites-available/owncloud.conf',
    ensure => present,
    owner  => 'root',
    group  => 'root',
    mode   => '0644',
    content => "
<VirtualHost *:80>
DirectoryIndex index.php index.html
DocumentRoot /var/www/owncloud
<Directory /var/www/owncloud>
  Options +FollowSymlinks -Indexes
  AllowOverride All
  Require all granted

  <IfModule mod_dav.c>
    Dav off
  </IfModule>

  SetEnv HOME /var/www/owncloud
  SetEnv HTTP_HOME /var/www/owncloud
</Directory>
</VirtualHost>
",
  }

}

```

Apply the puppet agent on the app, `test_puppet_agent`, the restart apache using `sudo systemctl restart apache2`

Connect to the public ip address of your app server, you should have this output:

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/6cfecce9-7a98-4d3d-9ab3-dd0db6f702bb)


# Configure the database
