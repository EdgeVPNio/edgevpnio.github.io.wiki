# Introduction  
This page details the steps to utilize the EdgeVPN software to spin up two overlay networks using a single instance. As of now Bounded Flood SDN protocol supports only one overlay, so other overlays will have to rely on STP protocol.  
# Getting the controller code and tincan executable  
Clone the following repository.
```
git clone https://github.com/EdgeVPNio/evio.git
``` 
copy controller directory into a folder of your choice, also copy the tincan executable. In the following example both of them have been copied to the path "/home/osboxes/Downloads/EVPN/".  
Create a config file for supporting two overlays, notice several modules have two sections corresponding to the two overlays. Keep in mind that the overlays should have non conflicting private IP subnets and the XMPP ID's used to bootstrap the two overlays should not be friends with each other. Shown below is a populated sample config file "mconfig.json".  
```
{
  "CFx": {
    "Model": "Default",
    "Overlays": [
      "A1A111A",
      "B1B111B"
    ],
    "NodeId": ""
  },
  "Logger": {
    "LogLevel": "DEBUG",
    "Device": "File",
    "Directory": "/home/osboxes/Downloads/EVPN/",
    "CtrlLogFileName": "ctrl.log",
    "TincanLogFileName": "tincan_log",
    "MaxFileSize": 10000000,
    "MaxArchives": 1
  },
  "Signal": {
    "Enabled": true,
    "Overlays": {
      "A1A111A": {
        "HostAddress": "192.168.81.133",
        "AuthenticationMethod": "PASSWORD",
        "Port": "5222",
        "Username": "sam@local",
        "Password": "sam"
      },
      "B1B111B": {
        "HostAddress": "192.168.81.133",
        "AuthenticationMethod": "PASSWORD",
        "Port": "5222",
        "Username": "sam2@local",
        "Password": "sam2"
      }
    }
  },
  "Topology": {
    "PeerDiscoveryCoalesce": 1,
    "Overlays": {
      "A1A111A": {
        "Name": "SymphonyRing",
        "Description": "Scalable Symphony Ring Overlay for Bounded Flooding.",
        "MaxSuccessors": 2,
        "MaxOnDemandEdges": 1,
        "MaxConcurrentEdgeSetup": 5,
        "Role": "Switch"
      },
      "B1B111B": {
        "Name": "SymphonyRing",
        "Description": "Scalable Symphony Ring Overlay for Bounded Flooding.",
        "MaxSuccessors": 2,
        "MaxOnDemandEdges": 1,
        "MaxConcurrentEdgeSetup": 5,
        "Role": "Switch"
      }
    }
  },
  "LinkManager": {
    "Dependencies": [
      "Logger",
      "TincanInterface",
      "Signal"
    ],
    "Stun": [
      "stun.l.google.com:19302",
      "stun1.l.google.com:19302"
    ],
    "Overlays": {
      "A1A111A": {
        "Type": "TUNNEL",
        "TapName": "tnl-"
      },
      "B1B111B": {
        "Type": "TUNNEL",
        "TapName": "chnl-"
      }
    }
  },
  "OverlayVisualizer": {
    "Enabled": false,
    "TimerInterval": 25,
    "WebServiceAddress": "34.209.33.166:5000",
    "NodeName": "nd-001"
  },
  "BridgeController": {
    "Dependencies": [
      "Logger",
      "LinkManager"
    ],
    "BoundedFlood": {
      "OverlayId": "A1A111A",
      "LogDir": "/home/osboxes/Downloads/EVPN/",
      "LogFilename": "bf.log",
      "LogLevel": "INFO",
      "BridgeName": "evio",
      "DemandThreshold": "100M",
      "FlowIdleTimeout": 60,
      "FlowHardTimeout": 60,
      "MulticastBroadcastInterval": 60,
      "MaxBytes": 10000000,
      "BackupCount": 0,
      "ProxyListenAddress": "",
      "ProxyListenPort": 5802,
      "MonitorInterval": 60,
      "MaxOnDemandEdges": 0
    },
    "Overlays": {
      "A1A111A": {
        "NetDevice": {
          "AutoDelete": true,
          "Type": "OVS",
          "SwitchProtocol": "BF",
          "NamePrefix": "evio",
          "MTU": 1410,
          "AppBridge": {
            "AutoDelete": true,
            "Type": "OVS",
            "NamePrefix": "brl",
            "IP4": "10.10.100.1",
            "PrefixLen": 16,
            "MTU": 1410,
            "NetworkAddress": "10.10.100.0/16"
          }
        },
        "SDNController": {
          "ConnectionType": "tcp",
          "HostName": "127.0.0.1",
          "Port": "6633"
        }
      },
      "B1B111B": {
        "NetDevice": {
          "AutoDelete": true,
          "Type": "OVS",
          "SwitchProtocol": "STP",
          "NamePrefix": "evio",
          "MTU": 1410
        }
      }
    }
  }
}

```  
Note, here we have two overlays with overlay ID's "A1A111A","B1B111B" respectively. While "A1A111A" uses SDN BoundedFlood, "B1B111B" uses STP. Another key difference between the two overlays is the fact that while "A1A111A" has a IPv4 address setup by the controller, "B1B111B" does not.
# Starting the instance  
Assuming that the XMPP server has been setup and the XMPP ID's are also properly configured.   
```
osboxes@godev:~/Downloads/EVPN$ ls
bf.log  config.json  controller  ctrl.log  ctrl.log.1  mconfig.json  tincan  tincan_log_0
osboxes@godev:~/Downloads/EVPN$
```  
Start the tincan and controller processes manually.  
```
sudo ./tincan &  
cd controller  
sudo python3 Controller.py -c ../mconfig.json &
```