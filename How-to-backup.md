If you need to backup your application, you can use the following script.  
In this script, we backup our application and the database to a dedicated FTP server.
You need to set a crontask to run this script


`#!/bin/sh`  

`#  transcoder_backup_script.sh`  
`#  script to backup bdd under mysql and archive site`  
`# backup bdd, backup site`  
`# send them to the FTP of backups`  
`#  Created by nmalservet on 19/06/2015.`  
`#`  
`FTPSERVER="backup.myftp.net 21"`  
`FTPUSER="userFTP"`  
`FTPPASSWORD="passFTP"`  
`BACKUPFOLDER="/root"`  
`FOLDERSRC="/var/www/transcoder/"`  
`SQLFILENAME=dump_transcoder_$(date +%y-%m-%d).sql`  
`FILENAME_BDD=archive_bdd_transcoder_$(date +%y-%m-%d).tar.gz`  
`FILENAME_SITE=archive_site_transcoder_$(date +%y-%m-%d).tar.gz`  
`FILENAME_ALL=archive_transcoder_$(date +%d).tar.gz`  
`BDDUSER="tcUser"`  
`BDDPASSWORD="tc@mypass"`  
`BDDNAME="transcoder"`  
  
`cd $BACKUPFOLDER`  
`echo "Backup and compress the DB under MySQL"`  
`mysqldump --user=$BDDUSER --password=$BDDPASSWORD $BDDNAME > $SQLFILENAME`  
`tar -zcf $FILENAME_BDD $SQLFILENAME`  

`echo "create an archive of the source folder"`  
`tar -czf $FILENAME_SITE $FOLDERSRC`  
  
`echo "create a common archive, bdd+site with number of the day(keep max 31 archives)"`  
`tar -czf $FILENAME_ALL $FILENAME_SITE $FILENAME_BDD`  
  
`echo "Send files to the FTP server"`  
  
`ftp -n <<END_SCRIPT`  
`open $FTPSERVER`  
`quote USER $FTPUSER`  
`quote PASS $FTPPASSWORD`  
`put $FILENAME_ALL`  
`quit`  
`END_SCRIPT`  

`echo "Delete local files"`  
`rm  $FILENAME_BDD`  
`rm  $SQLFILENAME`  
`rm $FILENAME_SITE`  
`rm $FILENAME_ALL`  

`echo "end of the backup process"`

* Run the script by a crontask. To do it, edit the crontab  
`crontab -e`
    * Add a crontask by adding a line like that  
      `0 19 * * * /data/scripts/transcoder_backup_script.sh  `
  
       NB : if you don't want to receive system notifications with this crontask, add at the end of the line `> /dev/null`
