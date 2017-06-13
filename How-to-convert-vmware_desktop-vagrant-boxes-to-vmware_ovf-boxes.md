The following steps can be performed to converts the bentos/centos-7.3 vmware_desktop box file to a vmware_ovf box that can be used to deploy using the vagrant_vcenter of vagrant_vcloud providers. You will need to have ovftool installed since it is handling the conversion of the virtual machine from .vmx to .ovf:

```
vagrant box add bento/centos-7.3
ls ~/.vagrant.d/boxes/bento-VAGRANTSLASH-centos-7.3/2.3.5/vmware_desktop/*.vmx
mkdir ~/centos-7.3/
ovftool -tt=ovf /root/.vagrant.d/boxes/bento-VAGRANTSLASH-centos-7.3/2.3.5/vmware_desktop/centos-7.3-x86_64.vmx ~/centos-7.3/centos-7.3.ovf
echo '{"provider":"vmware_ovf"}' >> ~/centos-7.3/metadata.json
touch ~/centos-7.3/Vagrantfile
cd ~/centos-7.3/
tar cvzf /root/centos-7.3-vmware_ovf-1.0.box ./*
vagrant box add ~/centos-7.3-vmware_ovf-1.0.box --name centos-7.3
```