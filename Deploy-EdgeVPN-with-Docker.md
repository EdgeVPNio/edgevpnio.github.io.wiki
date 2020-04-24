# Deploy EdgeVPN with Docker

## Introduction

This tutorial guides you through the process of deploying two EdgeVPN nodes using Docker - it is intended to be the first-time guide for users getting started with EdgeVPN. 

The tutorial assumes you have an XMPP server up and running, and user accounts setup, [as described in the tutorial on deploying an XMPP server using Docker](Deploy-a-test-XMPP-server-with-Docker)

## Installing dependences

Make sure you have Docker installed in your system. This tutorial has been tested on Ubuntu 18.04.
Additional dependences can be installed as follows:

sudo apt-get install -y openvswitch-switch \
                        python3 python3-pip python3-venv \
                        apt-transport-https \
                        ca-certificates \
                        curl git \
                        software-properties-common
