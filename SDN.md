# Software-Defined Networking
An networking approach that centralizes the _control plane_ into an application called a _controller_.

### SDN Architecture
```
                                         ┌────────────────┐
                                         |   Application  |
   Application Layer                     | (Python, Apps) |
   (Management Plane)                    └─────┬─────┬────┘ └───────────────────────────┬────────────────────────────┘
                                               |     |
   -----------------                        ( REST API )
                                               | NBI |
                                        ┌──────────────────┐
                                        |     Controller   |
   Control Layer                        | .--------------. |
   (Control Plane)                      | |   Cisco DNA  | |
                                        | `--------------` |
                                        └──┬────────────┬──┘
                                           |     SBI    |
   -----------------                       |   ( API )  |
                                          /              \
   Infrastructure Layer          +---(+)---+            +---(+)---+
   (Data Plane)                  |   R1    |            |   R2    |
                                 | .-----. |            | .-----. |
                                 | |Data | |            | |Data | |
                   ---(packet)---| |Plane| |--(packet)--| |Plane| |---(packet)---
                                 | `-----` |            | `-----` |
                                 +---------+            +---------+
```
> **NBI** (Northbound Interface) - human/apps-to-controller;  
> **SBI** (Southbound Interface) - controller-to-devices. **SBI** API can be OpenFlow, onePK, OpFlex, NETCONF or RESTCONF.  

 Notes | Data Plane | Control Plane | Management Plane
-------|------------|---------------|----------------
Functions | Data forwarding | Generating tables | Admins configuration
Examples | routing (match to routing-table), forwarding (match to MAC-table), de- & re-encapsulation, add & remove 802.1q tags, VPN (add new IP), NAT (changing IPs), dropping due to ACLs or port-security| Maintain routing table, ARP table, MAC address table, STP | SSH, Telnet, Syslog, SNMP, NTP, configuring commands


### [Cisco DNA Center](https://github.com/jibingl/CCNA-CCNP/wiki/DNA)

### [SD-WAN](https://github.com/jibingl/CCNA-CCNP/wiki/SD%E2%80%90WAN)

### [SD-Access](https://github.com/jibingl/CCNA-CCNP/wiki/SD%E2%80%90Access)