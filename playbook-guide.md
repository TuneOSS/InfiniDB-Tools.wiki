# Overview
Ansible playbooks for orchestrating and provisioning instances.  

Behaviors can be driven by variables with some samples provided in `vars/`.

ansible.cfg contains the default inventory location as `ec2.py`, if no `-i` option is given to `ansible-playbook`, then `ec2.py` will be used.  When executing playbooks that orchestrate instances, generally no inventory is needed as the instances that come online from orchestration will be placed into the `launched` group which subsequent steps of the playbooks will use.   


Example playbook execution.  This will orchestrate and provision instances on EC2 with TuneDB based on the variables defined in the sample `2um2pm.yml` var file.  The resultant cluster will named `my2um2pm`

```
ansible-playbook ec2_infinidb.yml -e "@vars/2um2pm.yml" -e "cluster_name=my2um2pm"
```
## Playbooks

### ec2.yml
Generic orchestration of instances onto EC2.  Will not provision anything after bringing the instance online.


### ec2_infinidb.yml


ansible-playbook ec2_infinidb.yml -e "@vars/2um2pm.yml" -e "cluster_name=test2um2pm"

ansible-playbook ec2_infinidb.yml -e "@vars/2um2pm.yml" -e "cluster_name=test2um2pm"

## Vars
There are mainly two sets of vars, ones that are needed for orchestrating instances and ones needed for provisioning.  In these playbooks that becomes the vars needed for EC2 and the vars needed for provisioning the system and TuneDB.

Various samples provided in `vars/` show different combinations of variables being used for scenarios.

The varfiles / variables passed to `ansible-playbook` with `-e` take precedence over the vars defined in the roles and playbooks themselves.  Most variables have defaults defined and for the most part, the vars that need to be overridden will look something like:

```
---
spot_price: 1.00
image_type: instance_backed
keypair: root
subnet: private-us-west-2c
instance_type: r3.2xlarge
instance_count: 4
infinidb_user: infinidb
infinidb_install_type: multinode_separate
infinidb_install_version: 4.7.1-1
um_count: 2
pm_dbroot_count: 1
validate_vars: true
```
Quick explanation of the variables shown above.  Most variables are simple values, and will be internally translated into a complete value, for instance the variable `image_type` will map the value given to an AMI ID that represents that value.  The AMI ID variable could also be overridden directly if wanted, but thats a more complicated example for a later time.

| Variable | Comment |
| --- | --- |
| spot_price  | If `0` then instance will be `normal`, otherwise `spot` with the value being the price requested |
| image_type | Defines the type of instance to bring up, there are 3 supported values of `instance_backed`, `ebs_backed` and `buildserver` | 
| keypair | Defines the EC2 keypair to be used with the instance, supported values are `root` and `infinidb`;  This is the SSH key used to login to the instance with after it is brought up. |
| subnet | Defines the subnet to bring the instance up in.  Just keep this `private-us-west-2c` for the most part, there are spot price differences between subnets, but not worth the hassle usually to manage that.  |
| instance_type | Defines the EC2 type of instance to bring up.  Any of the EC2 types can be used, however only a subset of the values have supporting templates defined in the playbooks which are `c3.2xlarge`, `m3.medium`, `r3.2xlarge`, `r3.xlarge`;  Turn off `validate_vars` to use other types.  These types have been ones the supported with existing var files and have additional meta information defined in the provisioning templates for their disk profiles. |
| instance_count | Defines how many instances to bring up |
| infinidb_user | Defines which user to install TuneDB under |
| infinidb_install_type | Defines what kind of TuneDB install to perform.  Valid values are `singlenode` and `multinode_separate`.  This dictates how the `postConfigure` is executed.
| infinidb_install_version | Defines the version of TuneDB to install.   This will look in the `infinidb_package_directory` location for packages matching the version specified. |
| um_count | If doing a `multinode_separate` install, defines how many nodes will be UMs | 
| pm_dbroot_count | Defines how many `dbroots` will be created per PM |
| validate_vars | Enable / disable var validation.  The playbook roles have a list of values they expect and have been validated to work with, disable this option if you are going off reservation :) | 

A more comphrehensive list of what variables can be overridden will be coming later, for the real curious, you can look in the various `roles/*/vars/` files.



## Scenarios
Various scenarios that can be achieved with combination of playbooks and vars

###Build Server
To get a build server for TuneDB which is a CentOS 5.9 with custom GCC toolchain that has been saved off into an AMI, you can use the `ec2.yml` playbook with the `build-server.yml` var file

```
ansible-playbook ec2.yml -e "@vars/build-server.yml" -e "cluster_name=buildserver"
```

You must manually provision the build server afterwards because Ansible will not be able to since CentOS 5.9 comes with Python 2.4 which is below the requirements of Ansible.  

Main thing that needs to be done is to install rpm-build as the AMI has not been refreshed yet with that system dependency.

```
yum install rpm-build
```

You can manually copy over the build script to perform TuneDB builds afterwards.

###TuneDB Instances
For the most part there is no difference in bringing up different types of TuneDB instances, whether they are single node, multi-node, or instance backed, ebs backed.  It is all variable driven.  Sample variable files have been provided for different scenarios.  You can use the samples as templates to create your own scenarios for your needs.

Use the `ec2_infinidb.yml` playbook which will orchestrate instances in EC2, and then provision the system and TuneDB.   Additionally provide a `cluster_name` when executing `ansible-playbook`.  You could provide `cluster_name` in your var file also, it is not included in the samples as they are more general than a specific cluster.

###Single Node

```
ansible-playbook ec2_infinidb.yml -e "@vars/singleNode_m3large.yml" -e "cluster_name=my_singlenode"
```

###2UM 2PM

```
ansible-playbook ec2_infinidb.yml -e "@vars/2um2pm.yml" -e "cluster_name=my_2um2pm"
```

###2UM 10PM

```
ansible-playbook ec2_infinidb.yml -e "@vars/2um10pm.yml" -e "cluster_name=my_2um10pm"
```
