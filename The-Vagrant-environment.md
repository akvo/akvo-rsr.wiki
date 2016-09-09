### System setup

If you have never used Vagrant or the RSR Vagrant development environment, follow these steps first.

1. Ensure you have at least Vagrant version 1.2.2 installed:
    ```bash
    $ vagrant --version
    vagrant version 1.2.2
    ```

   If you don't have Vagrant installed or if you have an old version installed, head over to http://vagrantup.com to get it.
   
2. Ensure you have Oracle VirtualBox installed. If not, you can get it at the [VirtualBox website](https://www.virtualbox.org/wiki/Downloads).

### Using the environment

* Run `vagrant up` to get the Vagrant machine running. Run `vagrant provision` to provision the VM with images and a test database. These commands can also be combined in `vagrant up --provision`.  The box provided for development is a virtualbox one. If you have `lxc` installed, `vagrant` try to use that.  You can explicitly specify the provider ( `vagrant up --provision --provider virtualbox` ) and avoid this. 
* When you are done developing, run `vagrant halt` to shut down the virtual machine, or it'll just sit there consuming system resources.
* Run `vagrant ssh` to ssh into the virtual machine. You will then be logged in as the `vagrant` user, who can use sudo without a password.
* The RSR application information is in `/var/akvo/rsr/`
* The `akvo-rsr` repository from your local machine is synced to the virtual machine, and the RSR application will restart when you make code changes.

### Django devserver
To run the Django devserver with code reloading and prints in the console:
```bash
$ cd scripts/devhelpers
$ sh supervisorctl.sh stop rsr && sh manage.sh runserver
```

### Useful scripts

There are a variety of useful scripts in `scripts/devehelpers`:
* `setup_etc_hosts.sh` will add the necessary IP/address combinations to your `/etc/hosts` file. `cleanup_etc_hosts.sh` will remove them again.
* `manage.sh` will connect to the virtual machine and run `python manage.py`. You can use it just like `python manage.py`, e.g., `manage.sh shell`
