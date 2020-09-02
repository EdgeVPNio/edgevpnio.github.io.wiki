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

The instructions below assume you are running in an EC2 instance with username ubuntu, home directory /home/ubuntu.

