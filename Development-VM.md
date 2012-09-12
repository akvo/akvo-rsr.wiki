WORK IN PROGRESS (code in the feature/dev-env branch) !!!

<pre>
> # on the host computer
$ # on the dev ubuntu VM
</pre>

When host is [configured](Development host setup). In the akvo-rsr repo:
<pre>
> vagrant up
> ./dev-env/1-on-host-download-assets.sh # Download of images will take some time
> vagrant ssh
</pre>
This will leave in a ssh session on the ubuntu VM as user "vagrant".<br>
We can continue on the vagrant VM:
<pre>
$ cd /var/akvo 
$ ./dev-env/2-on-client-load-assets.sh
$ ./start-dev-server.sh
</pre>
RSR should now be reachable on http://akvo.dev and http://akvo.akvoapp.dev. If you didn't configure your host computers DNS then http://33.33.33.15 will also work for non partner sites.<br>
<br>
To end session - kill the dev server and:
<pre>
$ exit
> vagrant suspend
</pre>
To resume the VM
<pre>
> vagrant resume
</pre>

At the moment MySQL export/importing is a manual step. It's fairly simple to do with Sequel pro but a bit hard to automate in a secure way.

------------------------------------------------
This is a description of how to get a local dev environement up and running with Vagrant. The goal is to have a RSR running so that it's reachable on http://akvo.dev and partner sites on http://akvo.akvoapp.dev. You should be able to work with your normal Mac tools but at the same time run RSR in an Ubuntu 12.04 VM which can be wiped and restarted without the need for a lot of Mac config. So in short: This setup will help you keep a clean Mac setup.

The setup involves two steps, first setup the host (your Mac) and then make sure the VM has an Akvo dev instance. The first step is a bit cumbersome but it's basically just a good setup with Nginx & Dnsmasq for your Mac so see it as a bonus to get that installed :-)

We will use homebrew to install packages to your Mac. There is installation instructions on https://github.com/mxcl/homebrew/wiki/installation. Homebrew needs Xcode and the Command Line Tools, you’ll need to enable them under Preferences > Downloads in Xcode.

* [Setup your Mac](Development-Mac-host-setup)
* [Setup the Dev VM](Development-Dev-VM-setup)