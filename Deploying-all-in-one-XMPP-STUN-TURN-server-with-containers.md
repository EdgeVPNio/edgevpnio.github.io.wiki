## Introduction

This document describes how to setup a server hosting XMPP, STUN/TURN services - essentially, all the services needed to bootstrap Evio overlays - using Docker containers on a cloud-hosted image. 

These steps have been tested with in Amazon EC2, using the standard Ubuntu 18.04 AMI.

### Overview and pre-requisites

The setup comprises of three containers:

* evio-mysql: holds databases for the XMPP and TURN containers
* evio-openfire: runs the Openfire XMPP server
* evio-coturn: runs the coturn STUN/TURN server

These are all containers available on Dockerhub. It is assumed you have Docker installed in your system. 

Ideally, you should run these on a VM that has a public IP address and a DNS name. Nonetheless, it does work with an Amazon instance without a static public IP address - we've tested it. 

The firewall/security group settings of the VM hosting these services needs to be setup so the following inbound ports are open:

```
Custom UDP  UDP  3478           0.0.0.0/0  STUN
Custom UDP  UDP  49160 - 59200  0.0.0.0/0  TURN
Custom TCP  TCP  5223           0.0.0.0/0  XMPP
Custom TCP  TCP  9090           0.0.0.0/0  OpenFire admin
Custom TCP  TCP  5222           0.0.0.0/0  XMPP
```

The instructions assume you are running in an EC2 instance with username ubuntu, with home directory /home/ubuntu. We'll use the convention below to denote running on the host vs. container, and within mysql:

```
$ a_host_command
# a_container_command
mysql> a_mysql_query
```

* Note: the instructions below are meant to serve as a guideline, and we do not go into best practices for setting up security, certificates, database backups, etc. The example uses *your_mysql_root_password* to refer to a password you setup for the MySQL server.


### Deploy MySQL container and create databases

Create a directory for your MySQL database on the host, and run the MySQL container mounting this volume:

```
$ mkdir mysql
$ docker run --name evio-mysql -e MYSQL_ROOT_PASSWORD=your_mysql_root_password -v /home/ubuntu/mysql:/var/lib/mysql -d mysql
```

Now log in to the container to create databases for openfire and turnserver:

```
$ docker exec -it evio-mysql bash
# mysql -u root --password=your_mysql_root_password
mysql> CREATE DATABASE openfire;
mysql> CREATE DATABASE turnserver;
mysql> \q
# exit
$
```

### Deploy Openfire container linked to MySQL

This command runs the Openfire container, and create an alias (db) to connect to the database container:

```
$ docker run -d -p 9090:9090 -p 5222:5222 -p 5269:5269 -p 5223:5223 -p 7443:7443 -p 7777:7777 -p 7070:7070 -p 5229:5229 -p 5275:5275 --link evio-mysql:db --name evio-openfire quantumobject/docker-openfire
```

Now you need to manually copy the MySQL schema from the evio-openfire to your host, then copy from your host to the evio-mysql container, and load to MySQL to create the proper tables Openfire needs:

```
$ docker cp evio-openfire:/usr/share/openfire/resources/database/openfire_mysql.sql openfire_mysql.sql 
$ docker cp openfire_mysql.sql evio-mysql:/openfire_mysql.sql
$ docker exec -it evio-mysql bash
# mysql -u root --password=your_mysql_root_password < /openfire_mysql.sql
```

You can verify the tables have been created as follows:

```
# mysql -u root --password=your_mysql_root_password 
mysql> SHOW TABLES;
+----------------------+
| Tables_in_openfire   |
+----------------------+
| ofExtComponentConf   |
| ofGroup              |
| ofGroupProp          |
| ofGroupUser          |
| ofID                 |
... and so on
```


