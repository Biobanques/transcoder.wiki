## Prerequisites

* Apache >= 2.4 
* PHP >= 5.4
* MySQL >= 5.4 
* Driver PHP-MySQL

## Installation
* Get the source code
* Copy the folder ./transcoder into your targeted folder, for example /var/www/transcoder
* Set the appropriate rights to the cache folders  
`>sudo chmod ugo+rwx /var/www/transcoder/protected/runtime/`    
`>sudo chmod ugo+rwx /var/www/transcoder/assets/`  
* Install the database under mysql server
  * create the database  
    `>create database transcoder`
  * create a user with admin rights on this database  
    `>CREATE USER 'tcUser'@'localhost' IDENTIFIED BY 'tc@mypass';`  
    `>GRANT ALL PRIVILEGES ON *.* TO 'tcUser'@'localhost' WITH GRANT OPTION;`  
  *init the db under mysql  
    `>source /var/www/transcoder/protected/data/dump_transcoder_v0.1.sql`  

* Set the  properties to access to the db
  * Edit /var/www/transcoder/protected/config/main.php
  * Set the lines related to the db access  
    `'db' => array(`  
            `'connectionString' => 'mysql:host=localhost;dbname=transcoder',`  
            `'emulatePrepare' => true,`  
            `'username' => 'tcUser',`  
            `'password' => 'tc@mypass',`  
            `'charset' => 'utf8',`  
        `),`



***

* Option 1 - create a virtualhost under Apache  
`<VirtualHost *:80>`  
`ServerAdmin mymail@gmail.com`  
`DocumentRoot "/var/www/transcoder/"`  
`ServerName transcoder.local  `  
`ErrorLog "/private/var/log/apache2/transcoder.error_log"  `  
`CustomLog "/private/var/log/apache2/transcoder.access_log" common  `  
        `<Directory "/var/www/transcoder/">  `  
            `Options Indexes FollowSymLinks   `  
            `AllowOverride All  `  
        `Require all granted  `  
        `</Directory>  `  
`</VirtualHost> `   

***

* Option 2 - create a suffix to an url  
`Alias /transcoder "/var/www/transcoder/"  `  
`<Directory "/var/www/transcoder/">  `  
	`Options FollowSymLinks Indexes  `  
	`AllowOverride all  `   
	`Order allow,deny  `  
	`allow from all  `  
	`#deny from all  `  
	`AddDefaultCharset utf-8   `  
`</Directory> ` 
 

* Restart your Apache server

* Check if it 's works locally  
http://localhost/transcoder  
or  
http://transcoder.local

