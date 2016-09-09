1. Make sure you have [Vagrant](https://www.vagrantup.com/) v1.2 or higher installed. If you've never used Vagrant before, have a look at our [Vagrant documentation](The-Vagrant-environment).

2. Clone the [Akvo RSR repository](http://github.com/akvo/akvo-rsr) to a local folder, e.g. ```~/dev/repos```:
    ```bash
    $ cd ~/dev/repos
    $ git clone https://github.com/akvo/akvo-rsr.git
    ```

3. Run the following setup scripts, which will add the correct settings to your /etc/hosts and add a local config file:
    ```bash
    $ sh scripts/devhelpers/setup_etc_hosts.sh
    $ cp akvo/settings/66_local.template akvo/settings/66_local.conf
    ```

4. Boot up Vagrant, and visit [http://rsr.localdev.akvo.org](http://rsr.localdev.akvo.org), which should display a local version of RSR.
    ```bash
    $ cd vagrant
    $ vagrant up --provision  #  Specify --provider virtualbox if vagrant tries to use lxc
    ```
    Note that the last step can take a while when it's run for the first time, since all dependencies and a test database will be downloaded.

**Back to:** [RSR developer environment](RSR_Dev-Environment)