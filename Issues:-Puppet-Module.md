# Issues we've faced

1. Permission errors with the sudo module


2. On the NTP module, when testing it comes up with this error: 

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/9603dfee-2133-4bcb-9038-99052510fcd3)

Giving me this error: Error: Could not retrieve catalog from remote server: Error 500 on SERVER: Server Error: Language validation logged 3 errors. Giving up (file: /etc/puppetlabs/code/modules/ntp_service/manifests/init.pp) on node mgmt-c.foo.org.nz



# Solutions


- Changed permissions for the sudo module


Correcting the directory?? 

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/2d3c0fc6-ed7b-4200-add0-ecd06311cce3)


