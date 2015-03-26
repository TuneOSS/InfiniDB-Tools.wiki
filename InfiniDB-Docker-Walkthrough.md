## Overview

This is not intended to be a thorough coverage of how to use Docker and all the different options / concepts available in it, but focus on the containerization of InfiniDB and some real world applicability of using InfiniDB + Docker.  This should though serve as a good starting point, with some touches of advance topics, for people familiar with InfiniDB (or any database really) to learn Docker.  

Hopefully too it spurs some innovative thoughts and ideas of what we all can accomplish leveraging the technologies.

## Contents



<!-- toc -->

* [Contents](#contents)
* [Dependencies](#dependencies)
* [Frequently Used Commands](#frequently-used-commands)
* [Getting Started](#getting-started)
  * [Application Containers](#application-containers)
    * [Playbook variables](#playbook-variables)
    * [Dockerfile](#dockerfile)
  * [Data Containers](#data-containers)
    * [Dockerfile](#dockerfile)
* [Usage](#usage)
  * [Frequent Options](#frequent-options)
  * [Application Containers](#application-containers)
  * [Data Containers](#data-containers)
  * [MySQL Client](#mysql-client)
* [Scenarios](#scenarios)
  * [Simple Database](#simple-database)
  * [Simple Database with Data Container](#simple-database-with-data-container)
    * [Volume Management](#volume-management)
    * [Archiving Data](#archiving-data)
  * [Multiple Versions with Same Data Container](#multiple-versions-with-same-data-container)
  * [Multitenant Single Server](#multitenant-single-server)
    * [Resource Constraints](#resource-constraints)
  * [Data Container with Specific Device](#data-container-with-specific-device)

<!-- toc stop -->


## Dependencies
Docker enabled host system  

* CoreOS Stable, [557.2.0](https://coreos.com/releases/#557.2.0) at time of writing, was used for these examples
 * EC2 AMIs from CoreOS available [here](https://coreos.com/docs/running-coreos/cloud-providers/ec2/) 
 * Contains [Docker 1.4.1](https://docs.docker.com/v1.4/release-notes/)
* OSX users should be able to use [boot2docker](https://docs.docker.com/installation/mac/) or a hypervisor with a docker capable VM.  

Base Linux OS container

* [CentOS containers](https://registry.hub.docker.com/_/centos/) from the [official docker repository](https://registry.hub.docker.com/) are used for the base of InfiniDB containers, in particular CentOS 6 which has known compatibility.  
* Distros that provide the system dependencies of InfiniDB should work

InfiniDB binary packages

 * Prebuilt packages available at: [https://mariadb.com/services/infinidb-services](https://mariadb.com/services/infinidb-services)
  * MariaDB has been providing support services for InfiniDB 
 * Can be built from source at: https://github.com/infinidb/infinidb

Ansible playbooks from are used to provision the system and perform InfiniDB installation.  

## Frequently Used Commands
These command are as of Docker 1.2, some can be achieved differently in Docker 1.3 / 1.4, such as `docker rm` which auto stops running instances.

```
# Build current image
docker build -t <TAG> .

# Build current image from scratch
docker build -t --no-cache <TAG> .

# Remove non-tagged images
docker rmi $(docker images -q -f dangling=true)

# Typical data container create
docker run --name=<NAME> <image>

# Typical application container create, remove on exit
docker run -d -i -t -P --rm --volumes-from=<DATA> --name=<NAME> <image>

# Stop and remove container, delete volume
docker stop <CONTAINER> && docker rm -v <CONTAINER>

# Stop all containers
docker stop $(docker ps -q)

# Remove all exited containers and their volumes
docker rm -v $(docker ps -a -q -f exited=1)

# Stop and remove all containers and their volumes
docker stop $(docker ps -q) && docker rm -v $(docker ps -a -q)

# Remove all orphaned volumes
docker-volumes rm $(docker-volumes list -q)
```

## Getting Started
Once the binary tarball has been downloaded or built, put them in the `./files/opt/infinidb/packages/database/` directory as this is where the playbooks will look during the install.  This is configurable with the `infinidb_package_directory` playbook variable.

In the examples, two versions of InfiniDB have been used, `4.6.0` and `4.6.3`, to enable some of the use cases which utilize multiple versions.

`build_images.sh` has been provided for convenience to build all images from top level directory and tag the latest.  This will generate a tar of the context to be passed to `docker build` which allows the `files` directory to be shared among the containers.  

```bash
#!/bin/bash

# There is no recurisve build all subdirs for docker and share context, just simple script to do so
# Docker 1.5 provides -f for specifying Dockerfile to use which simplifies this

# Execute subshell, && operations so build does not execute if cd fails
(cd infinidb-4.6.3-1 && tar -czvf - Dockerfile ../files | docker build -t infinidb:4.6.3-1 - && docker tag infinidb:4.6.3-1 infinidb:latest)
(cd data && docker build -t infinidb:data .)
```
TODO Update with Docker 1.5

### Application Containers
[Ansible](http://www.ansible.com/home) is used to provision the containers using the playbooks provided.  The playbooks will install the binary tarball of InfiniDB and run postConfigure with an input file generated from a template based on the variables.

Alongside the `Dockerfile` for the container, there is a `playbook_vars.yml` which contains the variable definitions to be used with the playbooks.  

#### Playbook variables
Each version of the application containers use the same vars for provisioning.  The only thing currently different among the various versions is the installation version of InfiniDB to be used.

```yaml
---
# Variables are mainly in the role vars which can be overriden here or with -e

# Simple root single node instance with 2 dbroots
cluster_name: infinidb

infinidb_package_directory: /opt/infinidb/packages/database/
infinidb_install_type: singlenode
infinidb_install_version: 4.6.3-1
infinidb_user: root

pm_dbroot_count: 2
```

`infinidb_install_type` must be `singlenode` as Docker based multiple node systems are not currenlty supported in the playbooks.  `multinode` support will require each container to also be running `sshd` to allow `postConfigure` to perform installation.  `supervisord` can be configured to provide this capability.

TODO update configure to use common playbook

Several installation vars must be defined also in `configure_infinidb_datadir.yml` as the playbook does not currently inherit the vars from `infinidb_common`.

#### Dockerfile
The `Dockerfile` for the different versions of InfiniDB are the same.  The vars passed to the playbook designate the version of InfiniDB to provision.  Should build differences become required for different versions, the `Dockerfile` for each can start to diverge.
 
Start off by preparing the container environment to be able to execute the playbooks.  boto is required to allow the playbooks to download from S3.

 
```dockerfile
RUN rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-6 \
	&& yum install -y gcc python-setuptools python-devel sudo tar \
	&& yum clean all \
	&& easy_install pip \
	&& pip install ansible supervisor
```

In order for the playbooks to be able to sudo to different users, `requiretty` needs to be disabled in `/etc/sudoers` of the container.  This occurs when performing nonroot installs of InfiniDB.

```dockerfile
RUN sed -i 's/.*requiretty$/#Defaults requiretty/' /etc/sudoers
```

The provisioning of the container occurs in the execution of two playbooks which are executed against `localhost` with `--connection=local`.  Variable file `playbook_vars.yml` is added to the container and used with the playbooks.

`infinidb.yml` is responsible for provisioning the base of the system and application, and then performs the InfiniDB install.   `service infinidb stop` is appended to the command to have the container stop and cleanup the service before exiting and committing.  This keeps runtime files from propagating into future container layers as subsequent `RUN` commands are executed.  Cleanup any `yum` caches that may have been made.

```dockerfile
RUN ansible-playbook -i localhost infinidb.yml -e "@vars/playbook_vars.yml" --connection=local && service infinidb stop && yum clean all
```

`configure_infinidb_datadir.yml` is responsible for separating the data from the application area of the InfiniDB install.  It will move the data portions to `/var/lib/Calpont` which will allow the usage of a data container and brings the layout of the system more in line with [FHS](http://www.linuxfoundation.org/collaborate/workgroups/lsb/fhs).  By having the data of the application under one common directory, the data container will be able to bind mount that directory to the host system. 

```dockerfile
RUN ansible-playbook -i localhost configure_infinidb_datadir.yml -e "@vars/playbook_vars.yml"
```

Port 3306 is exposed to the host and will be mapped to an ephemeral port.  

```dockerfile
EXPOSE 3306
```

TODO update with supervisord
`supervisord` is used to provide the long running process and allow the ability to have additional services in the container, such as `rsyslogd` or `sshd`.


```dockerfile
CMD ["/usr/bin/supervisord"]
```

### Data Containers
Providing an explicit `Dockerfile` for the data container makes it easier for the users to have the right data container, and allows naming of the containers (compared to dynamically creating a data container with `-v` when calling `docker run`)

#### Dockerfile

The `Dockerfile` for the data container is pretty simple and the main job is to provide the list of directories to be tracked as `volumes`.  

```
FROM          infinidb
VOLUME        ["/var/lib/Calpont"]
CMD           ["true"]
```

It has to use the `infinidb` image (doesn't matter which version) for the base as the `VOLUME` command will copy out the existing data in the directory to the host and then bind mount the directory back.  If a different base image was used, then the data in the application container would be overridden with whatever was at `/var/lib/Calpont` in the base image used.  The version does not matter because the data files for InfiniDB do not change structure release to release, if they did, then the data container would need to be provided for each version.

`/var/lib/Calpont` is the directory that `configure_infinidb_datadir.yml` separates the data into by default, use the variable `infinidb_data_directory` in `playbook_vars.yml` to override.  The bind mounts on the host will be located in the docker root, which is `/var/lib/docker` unless specified elsewhere with the `-g` option to the `docker` daemon.  You can always run `docker inspect` against a container to see where the `volume` is mounted.

The `true` command will allow the process to exit immediately and thus the container to exit.   The volume that was created for the data is not removed till the last container referencing is removed, which is what allows these data containers to be utilized while in a stopped state.

There is a [proposal](https://github.com/docker/docker/pull/8484) that will make `volumes` a first class citizen accessible by `docker volumes`.  This should allow easier management and open up the possibilities of different ways to create them.  

## Usage

After building the images, they should be available in the local repository which can be checked with `docker images`

```
~ ❯ docker images
REPOSITORY          TAG                 IMAGE ID            CREATED             VIRTUAL SIZE
infinidb            data                b5fb6144b4b3        16 minutes ago      758.6 MB
infinidb            latest              c4146da1b8d3        16 minutes ago      758.6 MB
infinidb            4.6.3-1             c4146da1b8d3        16 minutes ago      758.6 MB
centos              centos6             f6808a3e4d9e        4 days ago          215.7 MB
```

Use `docker run` with various options to create and start a container

### Frequent Options
TODO update with options based on Docker 1.5 and using supervisor
These are the typical options that are used when running `infinidb` containers

`-d` to detach from the running container after creating.  Not specifying this will put you inside the container and in the shell running the `supervisord` process.

`-P` to expose the ports to the host (ephemeral ports).  

`--name` to provide a name to reference container instance with

`--volumes-from` to utilize a data container

You could use `-p` to use a specific port mapping on the host.  This is generally not recommended as you will have to manage port conflicts if you bring up multiple containers.  See [Multitenant Single Server](#multitenant-single-server) for an example of this kind of scenario.  It can be useful in development or single tenant systems to have the ports statically mapped to the host.

### Application Containers

Each version of InfiniDB can be used to create and start a container.  Not specifying a version will result in the `latest` being used.   

To create an `infinidb` container use `docker run` with the options

```
~ ❯ docker run -d -P --name=infinidb infinidb
654ad05b60fbb7514b84d0e98e748b0c80e0dfbfadb6d904ff1568a307c03009
```

### Data Containers

To persist data between instantiations of a container, a data only container can be used.  These provide a way to perform volume mappings which are bind mounts of directories from the container to the host system.  See [Simple Database with Data Container](#simple-database-with-data-container) for an example of this scenario.

To create a `infinidb:data` container use `docker run` with the options 

```
~ ❯ docker run --name=DATA infinidb:data
8f2b90aac671def5426e81d71466e518d363e08690eacfd42e1cb050dc42b1c5
```

And then an application container which utilizes the data only container.

```
~ ❯ docker run -d -P --volumes-from=DATA --name=infinidb infinidb
dfdceee76808fd09556febcb840c39b47ac33db2d143f7f4e656697799f22bc2
```

### MySQL Client

Inside the InfiniDB application container is a MySQL client that can be used.   You can also use a separate container to provide a MySQL client.  If using CoreOS, you will have to use a MySQL client from inside a container.

The default password for the `root` user has been set to `password`

Using the running InfiniDB container:

```
~ ❯ docker exec -i -t simple_database /usr/local/Calpont/mysql/bin/mysql --defaults-file=/usr/local/Calpont/mysql/my.cnf -u root
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 3
Server version: 5.1.73 InfiniDB 4.6.3-1

Copyright (c) 2014, InfiniDB, Inc. and/or its affiliates. All rights reserved.
Copyright (c) 2000, 2013, Oracle and/or its affiliates. All rights reserved.

InfiniDB is a registered trademark of InfiniDB, Inc. and/or its affiliates.
Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql>
```

Using a separate container, in this case MariaDB:

```
~ ❯ docker pull mariadb
~ ❯ docker run -i -t --rm --link infinidb:mysql mariadb bash -c 'mysql -h"$MYSQL_PORT_3306_TCP_ADDR" -P"$MYSQL_PORT_3306_TCP_PORT" -uroot -p'
Enter password:
Welcome to the MariaDB monitor.  Commands end with ; or \g.
Your MySQL connection id is 6
Server version: 5.1.73 InfiniDB 4.6.3-1

Copyright (c) 2000, 2015, Oracle, MariaDB Corporation Ab and others.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

MySQL [(none)]>
```

To make life easier, create a function alias for the command.

```
~ ❯ function mysql() { docker run -i -t --rm --link $1:mysql mariadb bash -c 'mysql -h"$MYSQL_PORT_3306_TCP_ADDR" -P"$MYSQL_PORT_3306_TCP_PORT" -uroot -p'; }
~ ❯ mysql simple_database
Enter password:
```



## Scenarios

Now onto the fun part, actually using the containers :)

Here we will go through several different scenarios of using InfiniDB inside containers.   [Simple Database](#simple-database#) and [Simple Database with Data Container](#simple-database-with-data-container#) will serve as the detailed walkthroughs with the others showing advance usage that can be achieved.

Many of these scenarios are possible with real servers or VMs, but the amount of time to acquire them or provision them usually limits the ability to do so.  

### Simple Database
No data container will be used with this instance.   The data in this instance will be persisted till `docker rm` is performed on the container.  

Start an `infinidb` container with `docker run`.  

```
~ ❯ docker run -d -P --name=simple_database infinidb
0b9b8176cdcd590727881058113c0cce02cda3516107a65a55e264dc7db70b8d
~ ❯ docker port simple_database 3306
0.0.0.0:49157
```

Give InfiniDB a chance to become available, takes about ~60 seconds.  Usually by the time you have looked up the port and typed out the `mysql` command, `mysqld` is up, and InfiniDB is finishing initializing behind the scenes.  You will see an error message when executing a command if the system is not ready.

Lets also go ahead and create a simple table and insert a row to show how the data persistence works

```
~ ❯ mysql simple_database
Tue Mar 10 23:10:31 UTC 2014
Enter password:
Welcome to the MariaDB monitor.  Commands end with ; or \g.
Your MySQL connection id is 1
Server version: 5.1.73 InfiniDB 4.6.3-1

Copyright (c) 2000, 2014, Oracle, Monty Program Ab and others.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

MySQL [(none)]> use test;
Database changed
MySQL [test]> create table t (a int, b int) engine=infinidb;
ERROR 122 (HY000): System is not ready yet. Please try again.
MySQL [test]> create table t (a int, b int) engine=infinidb;
Query OK, 0 rows affected (0.79 sec)

MySQL [test]> insert into t values (1,1);
Query OK, 1 row affected (1.25 sec)

MySQL [test]> select * from t;
+------+------+
| a    | b    |
+------+------+
|    1 |    1 |
+------+------+
1 row in set (0.03 sec)

MySQL [test]>
```

Running `docker ps` we can see the container running 

```
~ ❯ docker ps
CONTAINER ID        IMAGE               COMMAND                CREATED             STATUS              PORTS                     NAMES
0b9b8176cdcd        infinidb:4.6.3      "/bin/sh -c 'service   2 minutes ago       Up 2 minutes        0.0.0.0:49157->3306/tcp   simple_database
```

It is possible to enter the container and additional commands such as `calpontConsole` 

```
~ ❯ docker exec -i -t simple_database /usr/local/Calpont/bin/calpontConsole getsystemstatus
getsystemstatus   Tue Mar 10 23:14:28 2014

System infinidb

System and Module statuses

Component     Status                       Last Status Change
------------  --------------------------   ------------------------
System        ACTIVE                       Tue Mar 10 23:11:22 2014

Module pm1    ACTIVE                       Tue Mar 10 23:11:18 2014

```

Aliases can be setup for common `docker exec` commands similary to how the alias was done for the MySQL client.

```
~ ❯ function calpontConsole() { docker exec -i -t $1 /usr/local/Calpont/bin/calpontConsole $2;  }
```

You can stop the container with `docker stop`, you will still see it with `docker ps -a`

```
~ ❯ docker stop simple_database
simple_database
~ ❯ docker ps -a
CONTAINER ID        IMAGE               COMMAND                CREATED             STATUS                     PORTS               NAMES
0b9b8176cdcd        infinidb:4.6.3      "/bin/sh -c 'service   7 minutes ago       Exited (0) 4 seconds ago                       simple_database
~ ❯
```

Run `docker start` to start the container back up. 

```
~ ❯ docker start simple_database
simple_database
~ ❯ calpontConsole simple_database getsystemstatus
getsystemstatus   Tue Mar 10 23:24:38 2014

System infinidb

System and Module statuses

Component     Status                       Last Status Change
------------  --------------------------   ------------------------
System        ACTIVE                       Tue Mar 10 23:24:34 2014

Module pm1    ACTIVE                       Tue Mar 10 23:24:28 2014
```

Reconnect with `mysql` and we can see our data is still here.  Be sure to get the new ephemeral port on the host with `docker port`.

```
~ ❯ mysql simple_database
Enter password:
Welcome to the MariaDB monitor.  Commands end with ; or \g.
Your MySQL connection id is 2
Server version: 5.1.73 InfiniDB 4.6.3-1

Copyright (c) 2000, 2014, Oracle, Monty Program Ab and others.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

MySQL [(none)]> use test;
Reading table information for completion of table and column names
You can turn off this feature to get a quicker startup with -A

Database changed
MySQL [test]> select * from t;
+------+------+
| a    | b    |
+------+------+
|    1 |    1 |
+------+------+
1 row in set (0.04 sec)

MySQL [test]>
```

To destroy the container we need to execute `docker rm` on the container while it is in a stopped state.

```
~ ❯ docker ps
CONTAINER ID        IMAGE               COMMAND                CREATED             STATUS              PORTS                     NAMES
0b9b8176cdcd        infinidb:4.6.3      "/bin/sh -c 'service   31 minutes ago      Up 11 minutes       0.0.0.0:49160->3306/tcp   simple_database
~ ❯ docker stop simple_database
simple_database
~ ❯ docker ps -a
CONTAINER ID        IMAGE               COMMAND                CREATED             STATUS                      PORTS               NAMES
0b9b8176cdcd        infinidb:4.6.3      "/bin/sh -c 'service   31 minutes ago      Exited (-1) 3 seconds ago                       simple_database
~ ❯ docker rm simple_database
simple_database
~ ❯ docker ps -a
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES
```

If we start up a new instance of the container, we will see that we have a fresh system and the data from the previous container is now gone.

```
~ ❯ docker run -d -P --name=simple_database infinidb
4021d709341b033f9410618fbe1b137bcb46334ee826cd23d188773e10ec5759
~ ❯ mysql simple_database
Enter password:
Welcome to the MariaDB monitor.  Commands end with ; or \g.
Your MySQL connection id is 1
Server version: 5.1.73 InfiniDB 4.6.3-1

Copyright (c) 2000, 2014, Oracle, Monty Program Ab and others.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

MySQL [(none)]> use test;
Database changed
MySQL [test]> show tables;
Empty set (0.00 sec)
```

### Simple Database with Data Container

By using a data container, we can have our data persist for future instantiations of the application container.  Lets perform similar steps that we did with [Simple Database](#simple-database#) scenario, but utilize a data container also to see the differences.  Then we will go through some of the management and archiving of `volumes` from the host.

Create an `infinidb:data` container.  There is no need for `-d` `-i` `-t` `-P` or other options, as we want this container to create and stop and just be available to inherit the `volumes` from it.  Do give it a `--name` though.

```
~ ❯ docker run --name=DATA infinidb:data
~ ❯ docker ps -a
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS                      PORTS               NAMES
b1ccc7248c1f        infinidb:data       "true"              23 seconds ago      Exited (0) 22 seconds ago                       DATA
```

Create an `infinidb` container and use the `--volumes-from` option to have it use the `DATA` container.  Then create a simple table and insert a row.

```
~ ❯ docker run -d -P --volumes-from=DATA --name=infinidb infinidb
3c2577617eddbf4f76f9333d4edc85d016c6e9f25ba7790e00cf5eabd0a1f73e
~ ❯ mysql infinidb
Enter password:
Welcome to the MariaDB monitor.  Commands end with ; or \g.
Your MySQL connection id is 1
Server version: 5.1.73 InfiniDB 4.6.3-1

Copyright (c) 2000, 2014, Oracle, Monty Program Ab and others.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

MySQL [(none)]> use test;
Database changed
MySQL [test]> create table t (a int, b int) engine=infinidb;
Query OK, 0 rows affected (0.43 sec)

MySQL [test]> insert into t values (1,1);
Query OK, 1 row affected (0.50 sec)

MySQL [test]> select * from t;
+------+------+
| a    | b    |
+------+------+
|    1 |    1 |
+------+------+
1 row in set (0.04 sec)

MySQL [test]>
```

Now lets stop the `infinidb` container and remove it with `docker stop` and `docker rm`.

```
~ ❯ docker stop infinidb
infinidb
~ ❯ docker rm infinidb
infinidb
~ ❯ docker ps -a
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS                   PORTS               NAMES
b1ccc7248c1f        infinidb:data       "true"              7 minutes ago       Exited (0) 7 minutes ago                     DATA
```

Create a new container for InfiniDB with the previous data container and lets check for the data.

```
~ ❯ docker run -d -P --volumes-from=DATA --name=infinidb infinidb
5573cf8a38da980f2efa1c22844bc6fa30ae5263095c02e4c146d58991114e1c
~ ❯ mysql infinidb
Enter password:
Welcome to the MariaDB monitor.  Commands end with ; or \g.
Your MySQL connection id is 1
Server version: 5.1.73 InfiniDB 4.6.3-1

Copyright (c) 2000, 2014, Oracle, Monty Program Ab and others.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

MySQL [(none)]> use test;
Reading table information for completion of table and column names
You can turn off this feature to get a quicker startup with -A

Database changed
MySQL [test]> select * from t;
+------+------+
| a    | b    |
+------+------+
|    1 |    1 |
+------+------+
1 row in set (0.30 sec)

MySQL [test]>
```
 
The data will be available as long as the `DATA` container is available.  Once the container is removed, the `volume` will be available till the last container referencing is removed, in this case the `infinidb` container.

```
~ ❯ docker rm DATA
DATA
~ ❯ docker ps -a
CONTAINER ID        IMAGE               COMMAND                CREATED             STATUS              PORTS                     NAMES
5573cf8a38da        infinidb:4.6.3      "/bin/sh -c 'service   5 minutes ago       Up 5 minutes        0.0.0.0:49171->3306/tcp   infinidb
~ ❯ mysql infinidb
Enter password:
Welcome to the MariaDB monitor.  Commands end with ; or \g.
Your MySQL connection id is 1
Server version: 5.1.73 InfiniDB 4.6.3-1

Copyright (c) 2000, 2014, Oracle, Monty Program Ab and others.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

MySQL [(none)]> use test;
Reading table information for completion of table and column names
You can turn off this feature to get a quicker startup with -A

Database changed
MySQL [test]> select * from t;
+------+------+
| a    | b    |
+------+------+
|    1 |    1 |
+------+------+
```

#### Volume Management

We can check where the bind mount is located on the host with `docker inspect`.  The `docker` daemon was started with `-g /mnt/ephemeral1/docker` to have its root moved from the default `/var/lib/docker`

```
~ ❯ docker inspect infinidb
...
    "Volumes": {
        "/var/lib/Calpont": "/mnt/ephemeral1/docker/vfs/dir/ae816c60c8c617ded9a3a255a34b6049b96db03134ab5dc7de1cb82f32372481"
    },
    "VolumesRW": {
        "/var/lib/Calpont": true
    }
...
```

If we start another `infinidb:data` container, we will see it get a different bind mount.

```
~ ❯ docker run --name=DATA infinidb:data
~ ❯ docker inspect DATA
...
    "Volumes": {
        "/var/lib/Calpont": "/mnt/ephemeral1/docker/vfs/dir/28b07eb3c6e7f1d092c9a5ea31ddce0e883066511aae6df47e5d52d99751cfd0"
    },
    "VolumesRW": {
        "/var/lib/Calpont": true
    }
...
```

While the `volume` is no longer available after performing `docker rm` on the data container (and no other containers reference) it, the reality is that it still exists on the host.

```
~ ❯ docker rm DATA
DATA
~ ❯ ls -la /mnt/ephemeral1/docker/vfs/dir/28b07eb3c6e7f1d092c9a5ea31ddce0e883066511aae6df47e5d52d99751cfd0/
total 4
drwxr-xr-x.  3 root root   17 Mar 18 17:11 .
drwx------. 19 root root 4096 Mar 18 17:11 ..
drwxr-xr-x.  6 root root   61 Mar 10 21:12 data
```

You must use `docker rm -v` to have the `volume` deleted from the host also.  Not doing so results in orphan `volume` directories overtime on the host that need to be cleared out.  You probably won't think of doing this till you have filled your disk and are out of space :)  When `docker volume` becomes available, it will be easier to manage these.  [docker-volumes](https://github.com/cpuguy83/docker-volumes) is available on github and is the precursor to the official `docker volumes`. 

```
~ ❯ docker run --name=DATA infinidb:data
~ ❯ docker inspect DATA
...
    "Volumes": {
        "/var/lib/Calpont": "/mnt/ephemeral1/docker/vfs/dir/f5b0176860aa1eb564891ec9aab8575722b385710465c3fcb214808caddace62"
    },
    "VolumesRW": {
        "/var/lib/Calpont": true
    }
...
~ ❯ ls -la /mnt/ephemeral1/docker/vfs/dir/f5b0176860aa1eb564891ec9aab8575722b385710465c3fcb214808caddace62/
total 4
drwxr-xr-x.  3 root root   17 Mar 18 17:24 .
drwx------. 20 root root 4096 Mar 18 17:24 ..
drwxr-xr-x.  6 root root   61 Mar 10 21:12 data
~ ❯ docker rm -v DATA
DATA
~ ❯ ls -la /mnt/ephemeral1/docker/vfs/dir/f5b0176860aa1eb564891ec9aab8575722b385710465c3fcb214808caddace62/
ls: cannot access /mnt/ephemeral1/docker/vfs/dir/f5b0176860aa1eb564891ec9aab8575722b385710465c3fcb214808caddace62/: No such file or directory
~ ❯
```

#### Archiving Data

While the bind mount is available on the host, it is best to perform archival from inside the container as that was the environment the data was created in.  Couple of the key issues that can arise are the portability of guid / uid attributes and the ability to follow symlinks correctly.  Additionally, this keeps the host from having to `docker inspect` the container to get details and perform actions, allowing the host to be agnostic of the internals of a container, and vice versa, allowing the container to be host independent.

Here we can see that the host is not aware of the `mysql:mysql` ownership of the `mysql` data folder

```
~ ❯ docker run --name=DATA infinidb:data
~ ❯ docker inspect DATA
...
    "Volumes": {
        "/var/lib/Calpont": "/mnt/ephemeral1/docker/vfs/dir/a9b4448663dc857142c4fa3e3ea7226fd46e7a7666a1c5bcdd2a5a8d9ef99a7a"
    }
...
~ ❯ ls -la /mnt/ephemeral1/docker/vfs/dir/a9b4448663dc857142c4fa3e3ea7226fd46e7a7666a1c5bcdd2a5a8d9ef99a7a/data/
total 0
drwxr-xr-x. 6 root root 61 Mar 10 21:12 .
drwxr-xr-x. 3 root root 17 Mar 18 17:37 ..
drwxr-xr-x. 7 root root 65 Feb 19 00:22 bulk
drwxr-xr-x. 3 root root 18 Mar 10 21:12 dbroots
drwxr-xr-x. 3  499  499 15 Mar 10 21:12 mysql
drwxrwxrwt. 4 root root 39 Feb 19 00:22 systemFiles
```

We can start a new `infinidb:data` container that uses the `volume` from the `DATA` container and override the `CMD` to perform an action.  As this is just a temporary container, we are also going to use the `--rm` option for `docker run` to have it automatically remove the container after running.  We cannot use `docker exec` because the `DATA` container is not running, it sits in an `exited` state.  Here we can see the correct environment.

```
~ ❯ docker run --rm --volumes-from=DATA --name=DATA-bkp infinidb:data ls -la /var/lib/Calpont/data
total 0
drwxr-xr-x. 6 root  root  61 Mar 10 21:12 .
drwxr-xr-x. 3 root  root  17 Mar 18 17:37 ..
drwxr-xr-x. 7 root  root  65 Feb 19 00:22 bulk
drwxr-xr-x. 3 root  root  18 Mar 10 21:12 dbroots
drwxr-xr-x. 3 mysql mysql 15 Mar 10 21:12 mysql
drwxrwxrwt. 4 root  root  39 Feb 19 00:22 systemFiles
```
 
The same thing can done to perform a `tar` for archiving.  While `tar` packages up the guid / uid, which is the same behavior as executing `tar` against the bind mount on the host, it also packages up the names which provides ability for different extracts later, see [GNU tar](http://www.gnu.org/software/tar/manual/html_section/tar_70.html#Attributes) for reference.  

Here we are going to also use `-v` with `docker run` to have the container bind mount a specific directory on the host, in this case the current directory, so we can retrieve our file.  

```
~ ❯ docker run --rm --volumes-from=DATA -v $(pwd):/backup --name=DATA-bkp infinidb:data tar cf /backup/Calpont.tar.gz /var/lib/Calpont/data
tar: Removing leading `/' from member names
~ ❯ ls -la
total 61812
drwxr-xr-x. 2 root root       27 Mar 18 18:12 .
drwxr-xr-x. 8 root root       81 Mar 18 18:12 ..
-rw-r--r--. 1 root root 63293440 Mar 18 18:12 Calpont.tar.gz
```

You could also retrieve the file by performing a `docker cp` instead of bind mounting a specific host folder.  This requires the container to still be available afterwards (do not use `--rm` with `docker run`).  This is useful alternative as you avoid having to expose host environment to the container through `docker run`, preserving the portability nature of containers.  

```
~ ❯ docker run --volumes-from=DATA --name=DATA-bkp infinidb:data tar cf /tmp/Calpont.tar.gz /var/lib/Calpont/data
tar: Removing leading `/' from member names
~ ❯ docker cp DATA-bkp:/tmp/Calpont.tar.gz .
~ ❯ ls
Calpont.tar.gz
~ ❯ docker rm -v DATA-bkp
DATA-bkp
```

Downside is that two file copies will be performed, once to the container filesystem, and then another to the host filesystem.  Executing in this fashion requires multiple commands and the container will need to be removed afterwards.

When executing anything with host specific bind mounts, you should avoid the possibility of clobbering the data in the host directory specified with a command ran from inside the container.  Here is an example in the extreme case involving `rm -rf`, doubt any of you would do this... :)  but it highlights the risk of exposing the host to the container.  

We have a couple of existing files in the current directory, and lets simulate a bash script being ran from `docker run`

 ```
~ ❯ ls
archive_20140310.tar.gz  archive_20140311.tar.gz
~ ❯ docker run --rm --volumes-from=DATA -v $(pwd):/backup --name=DATA-bkp infinidb:data /bin/bash -c "rm -rf /backup/*.tar.gz && tar cf /backup/Calpont.tar.gz /var/lib/Calpont/data"
tar: Removing leading `/' from member names
~ ❯ ls
Calpont.tar.gz
 ```
 
These kind of clobbering actions are typically done indirectly, such as a script that is available inside the container for performing an action and not coded with assumptions of being exposed to the host.  This can also be avoided by always creating a temporary workspace area to bind mount on the host, or using the multi-step way with `docker cp`.

### Multiple Versions with Same Data Container

With the application and data container being separate, we can bring up different versions of the application container and use the same data container.  This provides an easy way to try out development builds, perform testing across versions, and upgrades / rollbacks of an environment. 

This works because InfiniDB does not change the data structure of data files from build to build.  This is how upgrades are performed typically, when the application is uninstalled, the data area remains, and then a new version is installed.

Create an `infinidb:data` container and an `infinidb:4.6.0` container.  Then create a simple table with a row.  In these examples, login credentials have been stored in `~/.my.cnf` already.  We can see the version of the application when connecting in interactive mode.

```
~ ❯ docker run --name=DATA infinidb:data
~ ❯ docker run -d -P --volumes-from=DATA --name=infinidb-4.6.0 infinidb:4.6.0
912540c663ac7eaef6e604823235425091b73b54a85fbc196da2e16451ab2821
~ ❯ docker port infinidb-4.6.0 3306
0.0.0.0:49176
~ ❯ mysql -h 0.0.0.0 -P 49176 test -e "create table t (a int, b int) engine=infinidb;"
~ ❯ mysql -h 0.0.0.0 -P 49176 test -e "insert into t values (1,1);"
~ ❯ mysql -h 0.0.0.0 -P 49176 test
Reading table information for completion of table and column names
You can turn off this feature to get a quicker startup with -A

Welcome to the MariaDB monitor.  Commands end with ; or \g.
Your MySQL connection id is 5
Server version: 5.1.73 InfiniDB 4.6.0-1

Copyright (c) 2000, 2014, Oracle, Monty Program Ab and others.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

MySQL [test]> select * from t;
+------+------+
| a    | b    |
+------+------+
|    1 |    1 |
+------+------+
1 row in set (0.04 sec)

```

`docker stop` the `infinidb-4.6.0` container and create an `infinidb:4.6.3` container using the existing `DATA` container.  

TODO update mysql command with latest
```
~ ❯ docker stop infinidb-4.6.0
infinidb-4.6.0
~ ❯ docker run -d -P --volumes-from=DATA --name=infinidb-4.6.3 infinidb:4.6.3
47fa6cc4c8fd3619179676f5e64c0f76bfbc6683dd23280cd84cce2889574bef
~ ❯ mysql infinidb-4.6.3 test
Reading table information for completion of table and column names
You can turn off this feature to get a quicker startup with -A

Welcome to the MariaDB monitor.  Commands end with ; or \g.
Your MySQL connection id is 1
Server version: 5.1.73 InfiniDB 4.6.3-1

Copyright (c) 2000, 2014, Oracle, Monty Program Ab and others.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

MySQL [test]> select * from t;
+------+------+
| a    | b    |
+------+------+
|    1 |    1 |
+------+------+
1 row in set (1.26 sec)

```

We can `docker stop` the `infinidb-4.6.3` container and start the `infinidb-4.6.0` container back up.

```
~ ❯ docker stop infinidb-4.6.3
infinidb-4.6.3
~ ❯ docker ps -a
CONTAINER ID        IMAGE               COMMAND                CREATED             STATUS                      PORTS               NAMES
47fa6cc4c8fd        infinidb:4.6.3      "/bin/sh -c 'service   3 minutes ago       Exited (-1) 2 seconds ago                       infinidb-4.6.3
912540c663ac        infinidb:4.6.0      "/bin/sh -c 'service   6 minutes ago       Exited (-1) 3 minutes ago                       infinidb-4.6.0
7b627336bb52        infinidb:data       "true"                 6 minutes ago       Exited (0) 6 minutes ago                        DATA
~ ❯ docker start infinidb-4.6.0
infinidb-4.6.0
~ ❯ mysql infinidb-4.6.0 test
Reading table information for completion of table and column names
You can turn off this feature to get a quicker startup with -A

Welcome to the MariaDB monitor.  Commands end with ; or \g.
Your MySQL connection id is 1
Server version: 5.1.73 InfiniDB 4.6.0-1

Copyright (c) 2000, 2014, Oracle, Monty Program Ab and others.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

MySQL [test]> select * from t;
+------+------+
| a    | b    |
+------+------+
|    1 |    1 |
+------+------+
1 row in set (0.30 sec)
``` 

What would happen if you had both containers running the same time?  Probably not good things, namely concurrency issues, so don't do it.  InfiniDB was not built for this kind of workflow.   

There is not a mechanism today in docker to limit access or number of users of the data container.   There also isn't an outstanding issue or proposal for it, sounds like feature proposal writing time :)

### Multitenant Single Server  

One of the major benefits of containers is the ability provide a level of multi-tenancy with processes that typically were limited to one per host.  Resource isolation for processes is one of the primary reasons containers came into existence.

You could have multiple InfiniDB instances on a single machine, but it is not supported out of the box and requires heavy configuration to ensure isolation of the instances.  Even then there are system wide resources that clash such as `/var/lock/subsys/infinidb`.   You also must be mindful of any commands that result in system wide impact, such as `pkill -9 ProcMon`.

We can achieve a degree of multi-tenancy with InfiniDB utilizing containers, all without altering InfiniDB code / architecture.

Create two `infinidb:data` containers and two `infinidb` containers each utilizing one of the data containers.

```
~ ❯ docker run --name=DATA-1 infinidb:data
~ ❯ docker run --name=DATA-2 infinidb:data
~ ❯ docker run -d -P --volumes-from=DATA-1 --name=infinidb-1 infinidb
47c06e655633e02c7f1797dbf099b218c2568a2cb44e2c59401c11dbb44dd74c
~ ❯ docker run -d -P --volumes-from=DATA-2 --name=infinidb-2 infinidb
231dbebdd2d25c540b493f4b85b916fbbf1f74059a9730efc72d2d490fcd05be
~ ❯ docker port infinidb-1 3306
0.0.0.0:49191
~ ❯ docker port infinidb-2 3306
0.0.0.0:49192
```

We can connect to each container separately through the ephemeral port exposed on the host, `49191` and `49192`.  This is why it is important to not statically map ports in the `Dockerfile` or `-p` option with `docker run` as it would limit the flexibility to be able to operate in this manner.   

```
~ ❯ mysql infinidb-1 -e "show databases;"
+---------------------+
| Database            |
+---------------------+
| information_schema  |
| calpontsys          |
| infinidb_querystats |
| infinidb_vtable     |
| mysql               |
| test                |
+---------------------+
~ ❯ mysql infinidb-2 -e "show databases;"
+---------------------+
| Database            |
+---------------------+
| information_schema  |
| calpontsys          |
| infinidb_querystats |
| infinidb_vtable     |
| mysql               |
| test                |
+---------------------+
```

You could come up with a convention or some pattern to apply to the port mappings (e.g. `13306`, `23306` etc...), but if you are going to start to do that work, you might as well take the extra step to make it truely dynamic and agnostic to host specificities such as utilizing a directory service like [`etcd`](https://github.com/coreos/etcd) or [`zookeeper`](http://zookeeper.apache.org/) or [`doozer`](https://github.com/ha/doozerd).  These kind of service directories are going to be needed anyways as additional containers are added to the system.  [CoreOS](https://coreos.com/) developed [`etcd`](https://github.com/coreos/etcd) for this exact reason.

#### Resource Constraints
[CPU and MEM constraints](https://docs.docker.com/reference/run/#runtime-constraints-on-cpu-and-memory) can be provided with `docker run` to give dedication and prioritization to individual containers.  CPU allows `--cpuset` and `--cpu-shares` to define allocations and MEM allows `--memory` for defining memory limits.  You can also pass options directly to LXC with `--lxc-conf=[]`.  You probably should read up on [cgroups](https://wiki.archlinux.org/index.php/cgroups) and [lxc.container.conf](http://man7.org/linux/man-pages/man5/lxc.container.conf.5.html) before diving into that advanced level.

Lets recreate the two `infinidb` containers and split the CPU with one getting 25% and the other 75%.  There are 1024 CPU shares by [default](https://docs.docker.com/reference/run/#runtime-constraints-on-cpu-and-memory), so one will get 256 and other 768. 

```
~ ❯ docker stop infinidb-2 infinidb-1
infinidb-2
infinidb-1
~ ❯ docker rm infinidb-1 infinidb-2
infinidb-1
infinidb-2
~ ❯ docker run -d -P --cpu-shares=256 --volumes-from=DATA-1 --name=infinidb-1 infinidb
a3e0ed8276fcd5372fd772ea02535a98dcf02d00016c87ebcc4a29f3d5c600db
~ ❯ docker run -d -P --cpu-shares=768 --volumes-from=DATA-2 --name=infinidb-2 infinidb
6da1922ab0d93fe18502b4789944b65e20d9148fe06f7bc75770c924a85b7396
~ ❯ docker inspect infinidb-1
...
    "Config": {
        "CpuShares": 256,
        "Cpuset": "",
...
~ ❯ docker inspect infinidb-2
...
    "Config": {
        "CpuShares": 768,
        "Cpuset": "",
...
```

There is not a way with `docker` to alter these limits at runtime, but it is achievable working with `cgroups` directly.  [Docker Clustering](https://github.com/docker/docker/pull/8859) proposal mentions adding this ability.

[Proposal #8427](https://github.com/docker/docker/issues/8427) would allow containers to perform introspection to know their limits.  Currently you would have to store this information somewhere for the container to acccess when it was created (such as `etcd`) or mount specific directories from the host like `/sys` and `/proc`.

Alongside the cost efficiency of clustering instances, the real power in this degree of multi-tenancy comes as resource negotiators and schedulers are employed.  This is where you see [Docker Swarm](https://github.com/docker/swarm), [Mesosphere](https://mesosphere.com/), [AWS EC2 Container Service](http://aws.amazon.com/ecs/), [YARN](http://hadoop.apache.org/docs/current/hadoop-yarn/hadoop-yarn-site/YARN.html) and others come into the picture.  You can then start densifying resources and carve them into slices as needed, turning your machines from a fleet of servers each performing their job to a pool of resources available for scheduling jobs.

### Data Container with Specific Device

**_This scenario is not completely achievable without performing some interactions with the container after is started.  This scenario should get better as Docker matures._**

While you typically do not want to expose host specific information to the containers, there are performance and reliability optimizations that can be achieved by doing so.  Particularly the ability to map a data container to a specific device which can alleviate issues such as disk IO contention between containers, utilizing faster devices for certain containers, and provides robustness (such as EBS volumes).

`Dockerfiles` do not allow specifying host specific bindings as it would break the portability of them to be built from anywhere.  You can use `--device` to pass a specific device to the container, but the container would also need to be aware of that device.   While you can control the device name in the container, on the host it could be different from host to host.  Depending on the kernel, it could be `/dev/xvda` or `/dev/sda` or even could be offset to be `/dev/xvdf`.

Ideally it would be best to hide this mapping in the data container by using `--device` to map to a specific device that the application container expects, however `--volumes-from` does not include inheriting devices.  This behavior would allow the the data container to act as an ambassador to devices and volumes.  This could also limit operations requiring `--privileged` to be limited to the data container.  This [pattern](https://docs.docker.com/v1.3/articles/ambassador_pattern_linking/) exists already for networking but does not exist for volumes.   

You could use the `-v` option to specify the `device` which will make it act as a volume, and then will be inherited with `--volumes-from`.  However in order to work with the device, `mount` needs to be called, and that requires `--privileged` or `SYS_CAP_ADMIN` capabilities.

You could use `-v` to specify a host directory that has the device mounted.   Using `-v` will override any `VOLUME` directive in the `Dockerfile` specifying the same directory.  This is probably the best way to achieve this scenario while running the containers in `unprivileged` mode.   Otherwise init scripts would need to be introduced to the container to perform the `mount` and other system needs.  The downside is having to perform host operations before being able to run the container.

Lets look anyways how these different options behave.

Remember the `Dockerfile` defined a `VOLUME` of `/var/lib/Calpont` which we see coming from `/dev/xvdb`.  The additional `/dev/xvdb` mount points are `docker` providing local versions of `/etc/resolve.conf`, `/etc/hostname`, and `/etc/hosts`.

```
~ ❯ docker run -i -t --rm --name=DATA infinidb:data /bin/bash -c "mount"
rootfs on / type rootfs (rw)
/dev/mapper/docker-202:16-268589184-dae2e64b30742f8adb251bf1b2e961c2f847ae05582160e85858a6cf19fc42fc on / type ext4 (rw,context="system_u:object_r:svirt_sandbox_file_t:s0:c234,c909",relatime,discard,stripe=16,data=ordered)
proc on /proc type proc (rw,nosuid,nodev,noexec,relatime)
tmpfs on /dev type tmpfs (rw,context="system_u:object_r:svirt_sandbox_file_t:s0:c234,c909",nosuid,mode=755)
shm on /dev/shm type tmpfs (rw,context="system_u:object_r:svirt_sandbox_file_t:s0:c234,c909",nosuid,nodev,noexec,relatime,size=65536k)
devpts on /dev/pts type devpts (rw,context="system_u:object_r:svirt_sandbox_file_t:s0:c234,c909",nosuid,noexec,relatime,gid=5,mode=620,ptmxmode=666)
sysfs on /sys type sysfs (ro,seclabel,nosuid,nodev,noexec,relatime)
/dev/xvdb on /etc/resolv.conf type xfs (rw,seclabel,relatime,attr2,inode64,noquota)
/dev/xvdb on /etc/hostname type xfs (rw,seclabel,relatime,attr2,inode64,noquota)
/dev/xvdb on /etc/hosts type xfs (rw,seclabel,relatime,attr2,inode64,noquota)
tmpfs on /run/secrets type tmpfs (rw,context="system_u:object_r:svirt_sandbox_file_t:s0:c234,c909",nosuid,nodev,noexec,relatime)
/dev/xvdb on /var/lib/Calpont type xfs (rw,seclabel,relatime,attr2,inode64,noquota)
devpts on /dev/console type devpts (rw,seclabel,nosuid,noexec,relatime,gid=5,mode=620,ptmxmode=000)
proc on /proc/sys type proc (ro,nosuid,nodev,noexec,relatime)
proc on /proc/sysrq-trigger type proc (ro,nosuid,nodev,noexec,relatime)
proc on /proc/irq type proc (ro,nosuid,nodev,noexec,relatime)
proc on /proc/bus type proc (ro,nosuid,nodev,noexec,relatime)
tmpfs on /proc/kcore type tmpfs (rw,context="system_u:object_r:svirt_sandbox_file_t:s0:c234,c909",nosuid,mode=755)
```

An EBS device has been attached to the host at `/dev/xvdf`. 

Here the device is punched through, exists at `/dev/xvdf`, but no mount is created.

```
~ ❯ docker run -i -t --rm --device=/dev/xvdf:/dev/xvdf --name=DATA infinidb:data /bin/bash -c "mount | grep xvdf
~ ❯ docker run -i -t --rm --device=/dev/xvdf:/dev/xvdf --name=DATA infinidb:data /bin/bash -c "ls -l /dev/xvd*"
brw-rw----. 1 root root 202, 80 Mar 10 22:31 /dev/xvdf
```

We can also have the device mapped to a different name in the data container

```
~ ❯ docker run -i -t --rm --device=/dev/xvdf:/dev/xvdc --name=DATA infinidb:data /bin/bash -c "ls -l /dev/xvd*"
brw-rw----. 1 root root 202, 80 Mar 10 22:31 /dev/xvdc
```

Lets try to mount device directly in the container to `/mnt/ebs1`.  

```
~ ❯ docker run -i -t --rm --device=/dev/xvdf:/dev/xvdf --name=DATA infinidb:data /bin/bash -c "mkdir -p /mnt/ebs1 && mount /dev/xvdf /mnt/ebs1"
mount: permission denied
```

The container must be privileged to perform the `mount` command.

```
~ ❯ docker run --privileged -i -t --rm --device=/dev/xvdf:/dev/xvdf --name=DATA infinidb:data /bin/bash -c "mkdir -p /mnt/ebs1 && mount /dev/xvdf /mnt/ebs1  && mount | grep xvdf"
/dev/xvdf on /mnt/ebs1 type xfs (rw,seclabel,relatime,attr2,inode64,noquota)
```

You can also use `--cap-add SYS_ADMIN` to allow `mount`, see [linux capabilities](http://man7.org/linux/man-pages/man7/capabilities.7.html) for details on what operations each level allows.  `CAP_SYS_ADMIN` is essentially the same as level as `--privileged`, however docker performs some [actions](https://docs.docker.com/reference/run/#runtime-privilege-linux-capabilities-and-lxc-configuration) automatically when `--privileged` is specified..  `--cap-add` and `--cap-drop` are ways of limiting capabilities of the container. 

```
~ ❯ docker run --cap-add SYS_ADMIN -i -t --rm --device=/dev/xvdf:/dev/xvdf --name=DATA infinidb:data /bin/bash -c "mkdir -p /mnt/ebs1 && mount /dev/xvdf /mnt/ebs1  && mount | grep xvdf"
/dev/xvdf on /mnt/ebs1 type xfs (rw,seclabel,relatime,attr2,inode64,noquota)
```

Here we can see the difference of using `--device` and `-v` with `--volumes-from`

```
~ ❯ docker run --device=/dev/xvdf:/dev/xvdf --name=DATA-1 infinidb:data /bin/bash -c "ls -la /dev/xvd*"
brw-rw----. 1 root root 202, 80 Mar 9 22:06 /dev/xvdf
~ ❯ docker run -v /dev/xvdf:/dev/xvdf --name=DATA-2 infinidb:data /bin/bash -c "ls -la /dev/xvd*"
brw-rw----. 1 root disk 202, 80 Mar 10 21:43 /dev/xvdf
~ ❯ docker run --volumes-from=DATA-1 --rm -i -t --name=infinidb infinidb /bin/bash -c "ls -la /dev/xvd*"
ls: cannot access /dev/xvd*: No such file or directory
~ ❯ docker run --volumes-from=DATA-2 --rm -i -t --name=infinidb infinidb /bin/bash -c "ls -la /dev/xvd*"
brw-rw----. 1 root disk 202, 80 Mar 10 21:43 /dev/xvdf
```

On the host the device `/dev/xvdf` has been mounted to `/mnt/ebs1`, we can use `-v` to have the data container bind mount the directory, and `--volumes-from` will allow the application container to use it also.  This however has the side effect of overriding the `VOLUME` that was defined in the `Dockerfile`.  `test` is a file that exists on `/dev/xvdf` already.

```
~ ❯ docker run -v /mnt/ebs1:/var/lib/Calpont --name=DATA --rm infinidb:data /bin/bash -c "ls -l /var/lib/Calpont"
total 0
-rw-r--r--. 1 root root 0 Mar 9 20:32 test
```

We could define the mount to be at a different location, and now we can see `/mnt/ebs1` and `/var/lib/Calpont` are how we expected them.


```
~ ❯ docker run -v /mnt/ebs1:/mnt/ebs1 --name=DATA --rm infinidb:data /bin/bash -c "ls -l /var/lib/Calpont && ls -l /mnt/ebs1"
total 0
drwxr-xr-x. 6 root root 61 Mar 10 21:12 data
total 0
-rw-r--r--. 1 root root 0 Mar 9 20:32 test
```

Using `--volumes-from` we know see both of these `volumes` in the application container.

```
~ ❯ docker run --volumes-from=DATA --name=APP infinidb /bin/bash -c "ls -l /var/lib/Calpont && ls -l /mnt/ebs1"
total 0
drwxr-xr-x. 6 root root 61 Mar 10 21:12 data
total 0
-rw-r--r--. 1 root root 0 Mar 9 20:32 test
```

In order to map these directories together so the `data` directory goes to `/mnt/ebs1` and the specific device, we would have to perform some actions on the startup of the container to shuffle data around.  This needs to be done on the data container if possible as the application container can come and go and any actions performed there would have to be intelligent enough to recognize that initialization has already been done.

Lets do a simple `mv` and `ln -s` to make the `/var/lib/Calpont/data` reside in `/mnt/ebs1` in the data container.  The application container will inherit the `volumes` and the symlink will still be relevant and intact.

```
~ ❯ docker run -v /mnt/ebs1:/mnt/ebs1 --name=DATA infinidb:data /bin/bash -c "mv /var/lib/Calpont/data /mnt/ebs1/data && ln -s /mnt/ebs1/data /var/lib/Calpont/data && ls -l /var/lib/Calpont && ls -l /mnt/ebs1"
total 0
lrwxrwxrwx. 1 root root 14 Mar 9 22:39 data -> /mnt/ebs1/data
total 0
drwxr-xr-x. 7 root root 72 Mar 9 22:39 data
-rw-r--r--. 1 root root  0 Mar 9 20:32 test
~ ❯ docker run --volumes-from=DATA --name=APP infinidb /bin/bash -c "ls -l /var/lib/Calpont && ls -l /mnt/ebs1"
total 0
lrwxrwxrwx. 1 root root 14 Feb 21 22:39 data -> /mnt/ebs1/data
total 0
drwxr-xr-x. 7 root root 72 Mar 9 22:39 data
-rw-r--r--. 1 root root  0 Mar 9 20:32 test
```

These actions cannot be added to the `Dockerfile` because the `volumes` are not present at the time `docker build` is ran and specific host mappings cannot be performed in the `Dockerfile`.

There are probably several different ways to achieve the scenario, but it should be easier to achieve than it currently is today.