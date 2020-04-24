# Deploy a test XMPP server with Docker

## Introduction

EdgeVPN relies on XMPP services to bootstrap nodes into the VPN. This how-to guides you through the process of deploying an OpenFire XMPP server using Docker. 

**Note**: this how-to deploys OpenFire with an embedded database in a Docker container and is meant to be used as a starting point for testing - not to host a persistent MySQL and XMPP server. There are several options to host persistent OpenFire services on cloud providers, such as https://bitnami.com/stack/openfire

1. Install Docker

Make sure you have Docker installed in your system. This tutorial has been tested on Ubuntu 18.04. Follow a guide on how to install Docker for your system, e.g. https://docs.docker.com/engine/install/ubuntu/

2. Run OpenFire Docker container

We will use the Docker container from quantumobject

```
docker run --name openfire -d -p 9090:9090 -p 5222:5222 -p 5269:5269 -p 5223:5223 -p 7443:7443 -p 7777:7777 -p 7070:7070 -p 5229:5229 -p 5275:5275 quantumobject/docker-openfire
```

3. Configure OpenFire

* Point your browser to A.B.C.D:9090, where A.B.C.D is the IP address of the Docker host

* Select your language, continue

* For both XMPP domain and server host name, use openfire.local

* Select “Embedded database” and continue

* Select “default” for profile settings

* Enter your email address, and a password for the admin

* Login with user “admin”, and the password you just created

4. Let’s add test users and group them

You will now use the Web admin interface to create two test users and assign them to a group (i.e. they will join the same EdgeVPN) 

* Start by creating the two users:
** Navigate the user interface to Users/Groups -> Users -> Create New User (We’ll use password_test1 and password_test2 for the user passwords in the examples below; you may leave name and email blank)

* Then, create a group:
** Navigate the user interface to Users/Groups -> Groups -> Create New Group, and create grouptest1
** Select “Enable contact list group sharing”, and share group with “Users of the same group”
** Scroll down the interface to add users test1 and test2 to this group

5. Configure EdgeVPN

Follow the instructions on how to install EdgeVPN, and install the software in two computers. Configure each computer’s EdgeVPN config.json file. The important configuration entries to connect to your server are in the “Signal” module. Here’s the snippet for test1:

```json
  "Signal": {
    "Enabled": true,
    "Overlays": {
      "1010001": {
        "HostAddress": “A.B.C.D”,
        "Port": "5222",
        "Username": “test1@openfire.local”,
        "Password": “password_test1”,
        "AuthenticationMethod": "PASSWORD"
      }
    }
  },
```