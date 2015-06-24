### Overview

This wiki describes the detail and mechanism of deploying a multi-node Hadoop cluster on OpenStack cloud environment using Vagrant with openstack provider. 

This is base on [Bigtop-deploy](https://github.com/apache/bigtop/tree/master/bigtop-deploy)'s puppet recipe and vm deployment with vagrant 

### Components

* [Bigtop's vagrant recipe](https://github.com/apache/bigtop/blob/master/bigtop-deploy/vm/vagrant-puppet-vm/Vagrantfile) uses [a configuration file](https://github.com/apache/bigtop/blob/master/bigtop-deploy/vm/vagrant-puppet-vm/vagrantconfig.yaml) for vagrant, to make it very convenient for user to set up essential parameters of the cluster. And user can then spin up a Hadoop cluster with a simple `vagrant up` command. 
  * Bigtop's vagrant recipe uses it's [puppet modules](https://github.com/apache/bigtop/tree/master/bigtop-deploy/puppet) to automate the deployment of Hadoop
  * [vagrant-hostmanager plugin](https://github.com/smdahlen/vagrant-hostmanager) simply manages the `/etc/hosts` file in guest machines and optionally the host machine **would it work on os? tbd**

* [vagrant openstack provider](https://github.com/ggiamarchi/vagrant-openstack-provider) enables user to spin up, control and provision vms in OpenStack using vagrant

### Set Up

Install vagrant, download plugins, clone repo to local machine

    $ git clone https://github.com/apache/bigtop.git ~/bigtop-home
    $ mkdir ~/vagrant-puppet-os
    $ cd ~/vagrant-puppet-os
    $ vagrant init 
    $ vagrant plugin install vagrant-hostmanager vagrant-openstack-provider

Copy `vagrantconfig.yaml` file from `~/bigtop-home/bigtop-deploy/vm/vagrant-puppet-vm/` to `~/vagrant-puppet-os`

Download openstack rc file from Horizon and run this command to set up the environment variables

    $ source [openstack-rc.sh]

change `Vagrantfile` to match the one I upload....

* changes need to be made if want to push upstream
  * configuration using `vagrantconfig.yaml`  
  * enable local repo
  * vagrant-cachier plugin




