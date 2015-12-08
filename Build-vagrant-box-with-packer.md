Requirements:
https://www.packer.io/downloads.html

Vagrant:
https://www.vagrantup.com/downloads.html

Virtualbox: 
https://www.virtualbox.org/wiki/Downloads

Under windows I was using MobaXterm

**1.Export paths**

export PATH=:$PATH:/drives/d/ISO/PACKER/bin/:/drives/d/Programy/HashiCorp/Vagrant/bin:/drives/c/programy/oracle/virtualbox

**2.Fetch ISO**
cd /drives/d/ISO/
wget http://merlin.fit.vutbr.cz/mirrors/centos/7/isos/x86_64/CentOS-7-x86_64-DVD-1503-01.iso 

if you plan to use different iso please update file name in cent7.json and md5sum 

**3.Get the files**  

mkdir -p /drives/d/ISO/PACKER/http
mkdir /drives/d/ISO/PACKER/scripts

Fetch kickstart:
wget https://raw.githubusercontent.com/skowpio/docs-pub/master/PACKER/centos7_clean/http/ks.cfg -O /drives/d/ISO/PACKER/http/ks.cfg

Fetch all scripts from: 
https://github.com/skowpio/docs-pub/tree/master/PACKER/centos7_clean/scripts
to /drives/d/ISO/PACKER/scripts

Fetch packer def file: 
wget https://raw.githubusercontent.com/skowpio/docs-pub/master/PACKER/centos7_clean/centos7.json -O /drives/d/ISO/PACKER/centos7.json

**4. Build the box**
    cd /drives/d/ISO/PACKER/
 
    PACKER_LOG=1 packer build centos7.json

 or in without debug

    packer build centos7.json

**5. Register vbox**
 
    vagrant  box add centos7-clean builds/virtualbox-centos7.box

**6. Run** 
From any path - note that by deafult path from where the box will be run will be mount to vagrant box. 

    vagrant init cents7-clean

    vagrant up

**7. Enable GUI**
In Vagrantfile 

     config.vm.provider "virtualbox" do |vb|.
     vb.gui = true.
     end

**8. Rebuild box with changes made when it was running**

    vagrant package --base deployer_default_1449614430564_65692 --output deployer-dev-2

base name comes from:  C:\Users\pskowron\VirtualBox VMs

**DO NOT PUT THIS BOX WITH USER VAGRANT AND PASS VAGRANT INTO PROD.**

TODO: 
- check why vagrant don't like key auth 