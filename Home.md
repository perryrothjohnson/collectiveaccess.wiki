Welcome to the collectiveaccess wiki!

To download files off of OpenShift and onto your local machine's hard drive, use rsync.

For example, to retrieve an artifact photo, use the command:  
    `$ rsync -avz [12345]@collectiveaccess-cscdb.rhcloud.com:/var/lib/openshift/[12345]/app-root/runtime/repo/php/media/collectiveaccess/images/0/[file.jpg] /path/to/local/machine`