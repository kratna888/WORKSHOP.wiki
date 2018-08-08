Deployment Procedure 


Step1: git clone 


```
git clone https://github.com/kratna888/WORKSHOP
```
 
Step 2: update the hosts file 

```
/root/vancouver-lab/inventory 
vi hosts
```

Step 2: run the playbook which will setup the target host 

```
ansible-playbook create-lab-environments.yml -k
```

Step3:   Login into the undercloud VM and do Introspection of the overcloud nodes 

```
(undercloud) [stack@env-1-undercloud ~]$ Source /home/stack/stackrc
(undercloud) [stack@env-1-undercloud ~]$ openstack overcloud node import /home/stack/instack-env.json
(undercloud) [stack@env-1-undercloud ~]$ openstack overcloud node introspect --all-manageable --provide
```


This step will complete the introspection of 3 nodes ( Control, Contrail-Controller, and Compute ) 

Verify : 

```
(undercloud) [stack@env-1-undercloud ~]$ openstack baremetal node list
```
 


All 3 nodes should be in power off available state 

Step 4:   Start a Screen Session 

```
(undercloud) [stack@env-1-undercloud ~]$ screen
```

Step 5:  Start the Overcloud Deployment 

```
openstack overcloud deploy --templates tripleo-heat-templates -e docker_registry.yaml -e tripleo-heat-templates/environments/network-isolation.yaml -e tripleo-heat-templates/environments/docker.yaml -e tripleo-heat-templates/extraconfig/pre_deploy/rhel-registration/environment-rhel-registration.yaml -e tripleo-heat-templates/environments/contrail/contrail-services.yaml -e tripleo-heat-templates/environments/contrail/contrail-net.yaml --roles-file tripleo-heat-templates/roles_data_contrail_aio.yaml
```
 

The deployment takes about ~ 65 minutes 

Step 6: Log into the overcloud 

```
(undercloud) [stack@env-1-undercloud ~]$ source overcloudrc
```


Step 7: Download a cirros image 

```
(undercloud) [stack@env-1-undercloud ~]$ curl -O http://download.cirros-cloud.net/0.3.5/cirros-0.3.5-x86_64-disk.img
or
(undercloud) [stack@env-1-undercloud ~]$ curl -O http://10.10.17.101:/tinycore-in-network.qcow2
```


Step 8:  Image Create 

```
(undercloud) [stack@env-1-undercloud ~]$ openstack image create --container-format bare --disk-format qcow2 --file cirros-0.3.5-x86_64-disk.img cirros
or
openstack image create --container-format bare --disk-format qcow2 --file tinycore-in-network.qcow2 tiny
```


Step 9:  Flavor Create 


```
(undercloud) [stack@env-1-undercloud ~]$ openstack flavor create --public cirros --id auto --ram 64 --disk 0 --vcpus 1
```

Step 10:  Create a network and a subnet 


```
(undercloud) [stack@env-1-undercloud ~]$ openstack network create net1
```

```
(undercloud) [stack@env-1-undercloud ~]$ openstack subnet create --subnet-range 192.168.10.0/24 --network net1 sn1
```
 

Step 11 : Create an Instance 


```
(undercloud) [stack@env-1-undercloud ~]$  nova boot --image cirros --flavor cirros --nic net-id=`openstack network show net1 -c id -f value` --availability-zone nova:overcloud-novacompute-0.localdomain c1
or 
nova boot --image tiny --flavor cirros --nic net-id=`openstack network show net1 -c id -f value` --availability-zone nova:overcloud-novacompute-0.localdomain t1
nova boot --image tiny --flavor cirros --nic net-id=`openstack network show net1 -c id -f value` --availability-zone nova:overcloud-novacompute-0.localdomain t2
```
 
```
(undercloud) [stack@env-1-undercloud ~]$ nova list
```