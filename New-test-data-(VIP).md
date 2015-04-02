When we boot up vagrant there is a provision step that adds test data to the vagrant box. This data is downloaded and unpacked on the machine.

To build a new dataset:
When you have a vagrant box with the data you would like to save for us.  
$ Local machine  
€ Vagrant box  
¢ files.support.akvo-ops.org

```bash
$ cd vagrant
$ vagrant ssh
€ cd /var/akvo/rsr/code/data
€ ./dump.sh # This will create an rsr dump file.
€ exit
$ cd ../data/dump
```
Now there should be a file named rsr_dump.<timestamp>.tar.gz in the directory. When I wrote this I have a file called rsr_dump.20150325_102257.tar.gz. This is the state of the database + user images from the box. Since the provisioning script downloads this while provisioning - let's upload it to the files server and make it available for download.

I'm using my account "daniel" here, you'll have to use your own.
```bash
$ scp ./rsr_dump.20150325_102257.tar.gz daniel@files.support.akvo-ops.org:/srv/fileserver/devdbs/
$ ssh daniel@files.support.akvo-ops.org
¢ cd /srv/fileserver/devdbs
¢ chgrp fileserver rsr_dump.20150325_102257.tar.gz
```

Now the file is available for download we need to also reference it in the provision step.
In vagrant/provisioning/load_test_db.sh change "DUMP_URL" to reference the new filename.

Once that is done the the new data dump should be used!


## RSR dump file format
To be explained..
- pg_dump
- Django dump
- User uploaded db dirrectory
