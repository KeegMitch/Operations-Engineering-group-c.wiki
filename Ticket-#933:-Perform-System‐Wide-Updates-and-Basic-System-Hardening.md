Ticket: [#933](https://rttest.ict.op.ac.nz/Ticket/Display.html?id=933)
## Keep SSH Updated

- Inside the mgmt server, go inside this directory to create a new puppet module: `/etc/puppetlabs/code/modules`

- Inside that directory, do the following commands in order:

```
sudo mkdir update_ssh
cd update_ssh
sudo mkdir files
sudo mkdir manifests

cd manifests 
sudo touch init.pp

```

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/6f09917f-77ba-431c-8985-5950aaeadbc4)



## Disable Root Login


## Enable fail2ban


## Disable Password Authentication and Enable Public Key Authentication


## Regularly Monitor SSH Logs using Nagios


## Limit SSH Access
