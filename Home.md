Welcome to the collectiveaccess wiki!

To **download** files off of OpenShift and onto your local machine's hard drive, use rsync.

For example, to backup the mysql database, first login to phpMyAdmin. Then, use the following options:  
_Export Method:_ Custom  
_Database(s):_ Select All  
_Output:_ Check 'Save on server in the directory /tmp/'; for 'File name template', type `@SERVER@_%Y-%m-%d`  
_Format-specific options:_ Select 'structure and data'  
Click 'Go'  
Now, open a terminal on your local machine.  
Then, use the rsync command:  
`$ rsync -avz [12345]@[myapp]-[domain].rhcloud.com:/tmp/[@SERVER@_%Y-%m-%d.sql] /path/to/local/machine`  
ref: [http://fragments.turtlemeat.com/image2-mysql-database-backup-restore-phpmyadmin.php](http://fragments.turtlemeat.com/image2-mysql-database-backup-restore-phpmyadmin.php)  
ref: [http://www.rackspace.com/knowledge_center/article/how-to-backup-your-mysql-database-with-phpmyadmin](http://www.rackspace.com/knowledge_center/article/how-to-backup-your-mysql-database-with-phpmyadmin)  
ref [http://strftime.org](http://strftime.org)

Or, to backup ALL artifact photos, first open a terminal on your local machine. Then, use the rsync command:  
`$ rsync -avzr [12345]@[myapp]-[domain].rhcloud.com:/var/lib/openshift/[12345]/app-root/runtime/repo/php/media/collectiveaccess/images/0 /path/to/local/machine`  
ref: [http://stackoverflow.com/questions/25142885/how-can-i-use-rsync-in-scalable-openshift-application](http://stackoverflow.com/questions/25142885/how-can-i-use-rsync-in-scalable-openshift-application)  
ref: [http://docs.collectiveaccess.org/wiki/Backing_up_a_CollectiveAccess_installation](http://docs.collectiveaccess.org/wiki/Backing_up_a_CollectiveAccess_installation)

Or, to backup ALL artifact PDF docs, first open a terminal on your local machine. Then, use the rsync command:  
`$ rsync -avzr [12345]@[myapp]-[domain].rhcloud.com:/var/lib/openshift/[12345]/app-root/runtime/repo/php/media/collectiveaccess/workspace /path/to/local/machine`  

[BUG: doesn't work as of 2015-08-01] To **backup** the entire OpenShift application, use the command:  
`[12345]@[myapp]-[domain].rhcloud.com 'snapshot' > [myapp].tar.gz`  
ref: [https://developers.openshift.com/en/managing-backing-up-applications.html](https://developers.openshift.com/en/managing-backing-up-applications.html)