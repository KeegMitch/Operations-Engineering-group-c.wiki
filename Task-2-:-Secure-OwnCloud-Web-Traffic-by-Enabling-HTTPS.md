https://www.digitalocean.com/community/tutorials/how-to-create-a-self-signed-ssl-certificate-for-apache-in-ubuntu-20-04


Create the SSL key

```
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/ssl/private/apache-selfsigned.key -out /etc/ssl/certs/apache-selfsigned.crt
```

This command will prompt you for ansewrs to these questions, this is what I filled out


```
Country Name (2 letter code) [XX]:NZ
State or Province Name (full name) []:.
Locality Name (eg, city) [Default City]:.
Organization Name (eg, company) [Default Company Ltd]:.c
Organizational Unit Name (eg, section) []:.
Common Name (eg, your name or your server's hostname) []:owncloud
Email Address []:.
```