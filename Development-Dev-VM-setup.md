WORK IN PROGRESS

The Akvo repo includes a Vagrantfile in it's root. This is where all the setup is done. 

Make sure you have a precise box installed
$ vagrant box list
precise
When we boot the box you will be prompted for your admin pass, this is so Vagrant can mount it's nfs share with your host computer. Puppet will make sure that all needed software is in place to expect a rather long startup procedure at the first boot.
$ vagrant up
The VM is not ready for use
$ vagrant ssh
You should now be able to find the RSR mounted in /var/akvo. So now you can run the VM code from that dir while working on it from the Mac host. The VM Nginx setup expects RSR to run on port 1337.

When work is done we can now suspend the VM with 
$ vagrant suspend
and when we start working again 
$ vagrant resume
If you want to reboot the VM (e.i. if you change nfs shares)
$ vagrant reload
You can also shutdown the VM with
$ vagrant halt
If you want to re-provision (make sure all software is installed
$ vagrant provision

## Virtualbox guest additions
Virtualbox uses guest additions and if you update Virtualbox you will need to update the VM installed guest additions. http://vagrantup.com/v1/docs/base_boxes.html
1. Make sure you enable gui mode in the Vagrantfile
2. $ vagrant reload // to get the gui window
3. Click the menu item "Install Guest Additions" from the Devices menu
4. $ sudo apt-get install linux-headers-$(uname -r) build-essential
5. $ sudo mount /dev/cdrom /media/cdrom
6. $ sudo sh /media/cdrom/VBoxLinuxAdditions.run
you will see a message about how X11 fails to install, that is fine. X11 is not installed.

### Build Virtualenv
$ scripts/dev-vm/....sh

### Download RSR assets from test
On host run script..

### Export Mysql Db from test

### Import Mysql db from test

### Configure 60-local.conf settings