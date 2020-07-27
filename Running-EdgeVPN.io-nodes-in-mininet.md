## Introduction

This document describes how to run EdgeVPN.io nodes as endpoints in a simulated Mininet network. 

[Mininet](http://mininet.org/) allows you to create virtual networks with emulated links, where you can control link topology, latency and bandwidth. This allows great flexibility in running test environments and performance evaluations with large numbers of EdgeVPN.io nodes in a single server. This tutorial uses the [Containernet](https://containernet.github.io/) extensions to Mininet, where it is possible to run Docker containers as host endpoints.

## Roadmap

The setup to run an emulated network requires the following steps, which have been tested on an Ubuntu 18.04 platform:

* Install Docker and mininet/containernet on your host
* Deploy an Openfire container to serve as a local XMPP server
* Configure and deploy a Mininet topology (using Python APIs) with two or more Docker evio-node-mininet containers
* Configure and deploy EdgeVPN.io in the above containers

## Install Docker and mininet/containernet on your host

[Follow the EdgeVPN.io documentation](/dockeredgevpn) on how to configure Docker for your host

[Follow the instructions from the Containernet manual](https://containernet.github.io/#installation) to install Mininet and Containernet on your host


