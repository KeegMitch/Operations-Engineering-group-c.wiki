Manual backup command

```sudo rsync -avz /var/www/owncloud/ group-c@backup-c:/home/group-c/ownclould_backup/```

At 10:37 and 11:19 resived critcal messages on slack for the http check. Discoverd that the owncloud was down and not responding. Found that the Apache2 was stoped, Started it again and got a new error.

![image (1)](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/104882397/20d3898a-1461-4e69-8bf9-6a8030550169)


Checked the logs for any other issues that may be causing the down time using 


```
 sudo tail -n 100 /var/log/apache2/error.log
``` 


![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/104882397/b29ef255-98e0-41e5-a308-0b70c9606a54)


var/www/owncloud/config/config.php


```
<?php
$CONFIG = array (
  'updatechecker' => false,
  'instanceid' => 'oc106zisx7h1',
  'passwordsalt' => '6cswAylxuDIJOtWz9DSlAYo3dtw5JF',
  'secret' => '9K9g6jcf2Vn1ygvO6cIkgLsyfikASw0Co3NIWK85p5TNbwze',
  'trusted_domains' =>
  array (
    0 => '13.75.139.57',
  ),
  'datadirectory' => '/var/www/owncloud/data',
  'overwrite.cli.url' => 'http://13.75.139.57',
  'dbtype' => 'mysql',
  'version' => '10.14.0.3',
  'dbname' => 'owncloud',
  'dbconnectionstring' => '',
  'dbhost' => 'db_c',
  'dbtableprefix' => 'oc_',
  'dbuser' => 'owncloud',
  'dbpassword' => '**********', //Wrong Password
  'allow_user_to_change_mail_address' => '',
  'logtimezone' => 'UTC',
  'apps_paths' =>
  array (
    0 =>
    array (
      'path' => '/var/www/owncloud/apps',
      'url' => '/apps',
      'writable' => false,
    ),
    1 =>
    array (
      'path' => '/var/www/owncloud/apps-external',
      'url' => '/apps-external',
      'writable' => true,
    ),
  ),
  'installed' => true,
);
Syntax Error

```