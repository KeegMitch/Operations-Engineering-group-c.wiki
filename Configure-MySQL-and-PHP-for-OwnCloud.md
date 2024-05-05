# Configure MySQL remote login and install MySQL server

The following commands are being used in the database server:

```
sudo apt update
sudo apt install mysql-client
```

Create an owncloud database:

```
sudo mysql -u root -p
CREATE DATABASE owncloud;
GRANT ALL ON owncloud.* to 'owncloud'@'app-c.foo.org.nz' IDENTIFIED BY 'your_password'; # the "your password" part is not our actual password
FLUSH PRIVILEGES;
exit;

```

# Install php7.4


# Configure Apache Firewall



