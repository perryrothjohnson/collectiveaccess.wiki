Welcome to the collectiveaccess wiki!

To **download** files off of OpenShift and onto your local machine's hard drive, use rsync.

For example, to retrieve an artifact photo, first SSH into your openshift application:  
`$ ssh [12345]@[myapp]-[domain].rhcloud.com`  
`$ cd path/to/artifact/photo`  
Then, use the rsync command:  
`$ rsync -avz [12345]@[myapp]-[domain].rhcloud.com:/var/lib/openshift/[12345]/app-root/runtime/repo/php/media/collectiveaccess/images/0/[file.jpg] /path/to/local/machine`  
ref: [http://stackoverflow.com/questions/25142885/how-can-i-use-rsync-in-scalable-openshift-application](http://stackoverflow.com/questions/25142885/how-can-i-use-rsync-in-scalable-openshift-application)  
ref: [http://docs.collectiveaccess.org/wiki/Backing_up_a_CollectiveAccess_installation](http://docs.collectiveaccess.org/wiki/Backing_up_a_CollectiveAccess_installation)

To **backup** the entire OpenShift application, use the command:  
`[12345]@[myapp]-[domain].rhcloud.com 'snapshot' > [myapp].tar.gz`  
ref: [https://developers.openshift.com/en/managing-backing-up-applications.html](https://developers.openshift.com/en/managing-backing-up-applications.html)