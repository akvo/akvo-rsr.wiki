WORK IN PROGRESS

# Mac configuration
There is two things we need to make sure. The first is that Vagrant is installed and ready for use. Secondly is to make sure dev urls such as akvo.dev and akvo.akvoapp.dev resolves to the dev VM. This to be able to work with partner sites.<br>
<br>
We will use the de facto Mac package manager Homebrew. There is installation instructions on https://github.com/mxcl/homebrew/wiki/installation. Homebrew needs Xcode and the Command Line Tools, you’ll need to enable them under Preferences > Downloads in Xcode.

## Vagrant 4.1
Vagrant provides an easy way to handle Virtualbox VM's from your host machine. To run Vagrant on your Mac we need to install Virtualbox, RVM, Vagrant. At the moment 4.2 is not supported and we need to use 4.1.22 available at https://www.virtualbox.org/wiki/Download_Old_Builds_4_1

### Virtualbox
~~Download and install Virtualbox 4.1.* with the installer from
https://www.virtualbox.org/wiki/Download_Old_Builds_4_1 (4.1.22 at this time)~~
Since latest OS X Mountain Lion update breaks Virtualbox you need to get the hotfix, available at https://www.virtualbox.org/ticket/10965#comment:21. If you are running an older version of OS X the 4.1.22 available at https://www.virtualbox.org/wiki/Download_Old_Builds_4_1 works fine.

### RVM
RVM is the Ruby Version Manager. We need to install RVM since the default OS X ruby is locked and you don't have the permissions to install Ruby gems which Vagrant needs. If you are interested https://rvm.io/rvm/install/, otherwise just hit the oneliner and do the config:
<pre>
> curl -L https://get.rvm.io | bash -s stable --ruby
</pre>
If you use zsh you need to add these two lines at the END of your ~/.zshrc, for Bash you might just need the first line.
<pre>
source /Users/daniel/.rvm/scripts/rvm
source /etc/profile
</pre>

### Vagrant
Download the Vagrant installer from http://downloads.vagrantup.com/ and run it. By default Vagrant stores it's data in ~/vagrant.d/boxes and the Virtualbox VMs in ~/VirtualBox VMs/.

## Nginx
We will use Nginx to route different .dev urls to different ips. If we only want to do RSR work then one can skip Nginx and just route all .dev urls to the RSR ip (33.33.33.15) instead of localhost.
Install & setup Nginx on your local Mac to proxy to the correct port (VM). We will use Homebrew but will need to alter the default start config to be able to run on port 80. We will follow the guide on http://leonid.shevtsov.me/en/how-to-install-nginx-over-pow-in-os-x

### Install Nginx
We want to run Nginx on port 80 and also have nginx start on boot. This needs some tweaking on OS X. 

Homebrew will instal nginx in /usr/local/sbin/ so make sure it's on your path. (Inspiration from - http://leonid.shevtsov.me/en/how-to-install-nginx-over-pow-in-os-x#ixzz20DNh95d7)
<pre>
> brew install nginx
> cd <your akvo-rsr root dir>
> sudo cp ./scripts/dev-vm/nginx/nginx.plist /Library/LaunchDaemons/nginx.plist
> sudo chown root /Library/LaunchDaemons/nginx.plist
> sudo launchctl load -w /Library/LaunchDaemons/nginx.plist
</pre>
Configure Nginx with our template (it's configured for general use)
<pre>
> cp /usr/local/etc/nginx/nginx.conf /usr/local/etc/nginx/nginx.conf.backup
> cp ./scripts/dev-vm/nginx/nginx.conf /usr/local/etc/nginx/nginx.conf
</pre>

### Configure Nginx
We will setup a default static virtualhost to handle localhost and static.dev on port 80. This means that you can put assets in /var/www/ and reach them at http://localhost or http://static.dev. We will copy a index.html into the folder to be able to verify that everything is working.
<pre>
> sudo mkdir /var/www && sudo chown -R `whoami`:staff /var/www
> cp ./scripts/dev-vm/nginx/www/index.html /var/www/index.html
</pre>
### Configure akvo.dev virtualhost
<pre>
> cp ./scripts/dev-vm/nginx/akvo.dev /usr/local/etc/nginx/sites-available/akvo.dev
> ln -s /usr/local/etc/nginx/sites-available/akvo.dev /usr/local/etc/nginx/sites-enabled/akvo.dev
</pre>

### Start nginx
<pre>
> lauchctl load -w /Library/LaunchDaemons/nginx.plist
</pre>

## /etc/hosts
<pre>
Add "127.0.0.1	dev" to your /etc/hosts file
</pre>

## Dnsmasq
<pre>
> brew install dnsmasq
</pre>
Add line to the top of /opt/local/etc/dnsmasq.conf:
<pre>
address=/.dev/127.0.0.1
</pre>

## DNS setting
Make sure you to add 127.0.0.1 as your first DNS entry in 
System preferences - Network - Advanced - DNS 