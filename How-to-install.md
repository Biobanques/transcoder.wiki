# Prerequisites

* Apache >= 2.4 
* PHP >= 5.6
* MySQL >= 5.6 
* Driver PHP-MySQL

# Installation


## Load dependencies with Composer

* Move on project root folder

        cd /var/www/transcoder/
        composer update

## Create assets and  runtime folders, and set rights on needed folders


        cd ./transcoder/protected/
        sudo mkdir -p ./runtime
        sudo mkdir -p ./assets
        sudo chmod 777 ./runtime/
        sudo chmod 777 ../assets/
        sudo chmod 777 -R ./data/apps
 
## Install the database under mysql server
  * create the database  
    `mysql>create database transcoder`
  * create a user with admin rights on this database  
    `mysql>CREATE USER 'tcUser'@'localhost' IDENTIFIED BY 'tc@mypass';`  
    `mysql>GRANT ALL PRIVILEGES ON *.* TO 'tcUser'@'localhost' WITH GRANT OPTION;`  
  * init the db under mysql  
    `mysql>source /var/www/transcoder/protected/data/dump_transcoder_v0.1.sql`  

## Add application to Apache webserver (version 2.4)
* Create file /etc/apache2/sites-available/transcoder.conf, with the following content :

        <VirtualHost *:8080>

        DocumentRoot /var/www/transcoder/transcoder
        ErrorLog "/var/log/apache2/transcoder.error.log"

        ServerName transcoder.local
            <Directory "/var/www/transcoder/">
                Options FollowSymLinks Indexes
                AllowOverride all
                Require all granted
                AddDefaultCharset utf-8 
            </Directory>
        </VirtualHost>

* Add conf file to Apache enabled sites

        a2ensite transcoder.conf

* Restart Apache

        sudo service apache2 restart


## Update CommonProperties.php (if needed)

Set the right settings in ROOT/transcoder/CommonProperties.php

## Check if it 's works locally  

http://transcoder.local



## Unit and functional testing

**Functional testing settings depends on browser and selenium-server versions compatibility.
The following settings are working :**

* selenium-server-standalone 2.53.1 + chromedriver 2.23 + chrome 52.0
* selenium-server-standalone 2.53.1 + firefox 48.0
* selenium-server-standalone 2.44.0 + chrome 50.0

To launch tests (unit and functional), in ROOT folder (var/www/transcoder)

        phpunit

Testing report are available in ROOT/transcoder/protected/tests/reports