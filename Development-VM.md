WORK IN PROGRESS

Working branch (with all files) is in https://github.com/akvo/akvo-rsr/tree/feature/dev-vm

This is a description of how to get a local dev environement up and running with Vagrant. The goal is to have a RSR running so that it's reachable on http://akvo.dev and partner sites on http://akvo.akvoapp.dev. You should be able to work with your normal Mac tools but at the same time run RSR in an Ubuntu 12.04 VM which can be wiped and restarted without the need for a lot of Mac config. So in short: This setup will help you keep a clean Mac setup.

The setup involves two steps, first setup the host (your Mac) and then make sure the VM has an Akvo dev instance. The first step is a bit cumbersome but it's basically just a good setup with Nginx & Dnsmasq for your Mac so see it as a bonus to get that installed :-)

We will use homebrew to install packages to your Mac. There is installation instructions on https://github.com/mxcl/homebrew/wiki/installation. Homebrew needs Xcode and the Command Line Tools, you’ll need to enable them under Preferences > Downloads in Xcode.

* [Setup your Mac](Development-Mac-host-setup)
- [Setup the Dev VM](Development-Dev-VM-setup)