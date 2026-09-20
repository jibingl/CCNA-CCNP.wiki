# 🌲STP (802.1D)

### **Q: What is STP and why it's needed?**
Forming a loop-free switch network (layer 2). STP blocks data traffic at specific switchport interfaces, so a data packet won't travel back to its source.


### **Q: How does STP block interfaces?**
STP dynamically puts switchport into different states (as shown below) to receive, forward, or block data traffic.

Interfaces States | blocking | listening       | learning       | forwarding |
------------------|----------|-----------------|----------------|------------|
BPDUs             | receive  | receive/forward | send/receive   | send/receive | 
Data              | drop     | drop            | only learn MAC | send/receive/learn MAC |
Timer             | N/A      | 15s             | 15s            | N/A |
> **Listening** state is for an interface to wait for its final port role been decided.  
> **Learning** state means to learn MAC addresses.


### **Q: What is a BPDU?**
BPDU stands for Bridge Protocol Data Unit. They are STP management messages shared among switches. That is why switchports always accept BPDUs regardless.

BPDUs contain the root bridge ID, root path cost, and sender bridge ID, etc.   
Among those fields, a BPDU is considered better than another due to:

(Lower)           | --->               | --->           | --->             |
------------------|--------------------|----------------|------------------|
**Superior BPDU** | The root bridge ID | Root path cost | Sender bridge ID |

> - The better a BPDU, the better the access to the best root bridge.  
> - A bridge that receives a BPDU on a port better than the one it sends out, puts this port in blocking mode unless it is its root port.


### **Q: How does STP decide interface states?**
By checking switchport role. For example, a non-designated port is supposed to drop data traffic, so it will be placed to blocking state eventually.

<table>
  <tr>
    <th>Interface Role</th>
    <th>Designated</th>
    <th>Root</th>
    <th>Non-Designated</th>
  </tr>
  <tr>
    <td>Interface state</td>
    <td colspan="2">Listening -> Learning -> Forwarding</td>
    <td>Listening -> Blocking</td>
  </tr>
  <tr>
    <td>BPDUs</td>
    <td>send/forward</td>
    <td>receive</td>
    <td>receive</td>
  </tr>
  <tr>
    <td>Data</td>
    <td colspan="2">receive/forward</td>
    <td>drop</td>
  </tr>
</table>


### **Q: How a role being decided to a port?**
Thru an election process (3-step), which follows an election rule to determine port roles.

1. Elect __ONE__ ***root bridge*** which has all interfaces to be _d-port_.
2. Each remaining switch selects __ONE__ of its interfaces to be its ***r-port*** which always connect to _d-port_. 
3. Each remaining collision domain selects __ONE__ interface to be ***d-port***, then other interfaces are _nd-port_.  

Election (*Lowest*)                 | --> | --> | --> | --> |
------------------------------------|-----|-----|-----|-----|
1 - A **Root Bridge** per LAN         | BID |
2 - A **Root Port** per switch        | Root Cost | Neighbor BID | Neighbor Port ID | Local Port ID |
3 - A **Designated Port** per segment | Root Cost | Local BID | Local Port ID |
> Default _bridge priority_ is 32768 on all switches, so the MAC address is used as the tie-breaker to determine the _root bridge_.

Example of 4 switches:
```
        root-bridge                       
        SW1-BID_32769                        SW2-BID_32769
        MAC_a.a.a                             MAC_b.b.b
    ------[=]-g0/0-----------------------g1/0-[=]------            d: designated port
      f1/0 |   d                           r   | g0/0              r: root port
       d   |                                   |   d               nd: non-designated port
           |                                   |                   
       r   |                                   |   r               Note: MAC addresses are simplified. 
      f1/1 |   nd                          d   | g0/0                
    ------[=]-f1/2-----------------------f1/1-[=]------
         SW3-BID_32769                       SW4-BID_32769
         MAC_c.c.c                           MAC_d.d.d
```

---


### **Q: How does a BID format look like?**

`Bridge ID` = `Bridge Priority (4-bit)` + `Extended System ID (VLAN #) (12-bit)` + `MAC Address (32-bit)`  

Value of BP = [ 32768|0 ] + [ 16384|0 ] + [ 8192|0 ] + [ 4096|0 ]  
> Example: If BP sets to 1001, value of BP is (32768+0+0+4096).
```
       Bridge Priority      |         Extended System ID (VLAN #)
+------+------+------+------+------+------+------+------+------+------+------+------+------+------+------+------+
|32768 |16384 |8192  |4096  | 2048 | 1024 |  512 |  256 |  128 |  64  |  32  |  16  |   8  |   4  |   2  |   1  |
```

---

# 🌲RSTP (802.1W)

### Interfaces States
Interfaces States | discarding | learning | forwarding |
---|---|---|---|
BPDUs | receive | receive/forward | send/receive | 
Data | drop | only learn MAC | send/receive/learn MAC |
Timer | N/A | 15s | N/A |

```
        root-bridge (primary)                     (root secondary)
        SW1-BID_24577                             SW2-BID_28673         
    ------[=]-g0/0----------------------------g1/0-[=]------            d: designated port
      f1/0 |   d                                r   | g0/0              r: root port
       d   |                                        |   d               a: alternate port
           |                                        |                   b: backup port
       r   |                                        |   r                           
      f1/1 |   a                                d   | g0/0              UplinkFast: al-port move to forwarding immediately.
    ------[=]-f1/2------------[Hub]-----------f1/1-[=]------            
         a | f2/2              | |             f1/2 | b
           `-------------------` `------------------`   
         SW3-BID_32769                           SW4-BID_32769
         MAC_c.c.c                               MAC_d.d.d
```

### RSTP _vs_ STP
Paras | Hello Originated | Hello Timer | BPDU Age | BPDU dst_MAC |
------|------------------|-------------|----------|--------------|
STP/PVST | Root bridge | 2s | 10\*2s| 0180-c200-0000 |
RSTP/PVST+ | All switches | 2s | 3\*2s | 0100-0ccc-cccd |

### Cost Table
Speed | STP Cost | RSTP Cost |
------|----------|-----------|
10 Mbps |100|2,000,000|
100 Mbps |19|200,000|
1 Gbps |4|20,000|
10 Gbps |2|2,000|
100 Gbps |X|200|
1 Tbps |X|20|

---

# 🌲MSTP (802.1s)
Multiple Spanning Tree (MST) Protocol. More details refer to Cisco docs [here](https://www.cisco.com/c/en/us/support/docs/lan-switching/spanning-tree-protocol/24248-147.html)

Instead of creating a spanning tree instance per each VLAN, MST groups multiple VLANs into a spanning tree instance, which dramatically reduces the number of STP instances needed.

Terminology | Full Names | IEEE | Explanations |
------------|------------|------|--------------|
**CST** | Common Spanning Tree | 802.1d | The only one spanning tree instance is for the entire bridged network, regardless of the number of VLANs. |
**MST Region** |  | 802.1s | A region is a group of switches placed under a common MST instance. | 
**IST** | Internal Spanning Tree | 802.1s | The only one RSTP instance avalible for the entire bridged network under MST context and simply equivalent to a CST in STP. |
**MSTIs** | Multiple Spanning Tree Instance(s) | 802.1s | RSTP instances only exist in a MST region. |

---

# 🌲Spanning Tree Load-Balancing
PVST/PVST+ stands for Per-VLAN Spanning Tree which can be used to balance layer 2 traffic by implying different STP setting on each VLAN.
```
                            PC_vlan10                 root-B     PC_vlan10
                  SW1       |                          SW1       |                      SW1       
ISP1------(+)-----[=]------[=]----PC_vlan20            [=]-d--r-[=]                     [=]-d--a-[=]----PC_vlan20
           |       | \    /                            d| \d   /a                       r| \d   /r 
           |       |   \/                               |   \/                           |   \/
           |       |   /\                               |   /\                           |   /\
           |       | /    \                            r| /d   \r                       d| /d   \a
ISP2------(+)-----[=]------[=]----PC_vlan20            [=]-d--a-[=]                     [=]-d---r[=]----PC_vlan20
                  SW2       |                          SW2       |                       SW2
                            PC_vlan10                            PC_vlan10              root-B

SW1(config)#spanning-tree vlan 10 root primary              //Set switch's BID as 24576 by default, or less than current-lowest BID by 4096.
SW1(config)#spanning-tree vlan 20 root secondary            //Set switch's BID as 28672 by default.

SW2(config)#spanning-tree vlan 20 root primary
SW2(config)#spanning-tree vlan 10 root secondary
```

---

# 🌲Other Learning Points

### **Q: What dose the command `spanning-tree vlan 1 root primary` do?**  
__primary__ = set priority to 24576, or 4096 lower than the current Root Bridge (if setting the priority to 24576 wouldn't make this switch the Root).  

### **Q: Can `primary` guarantee the Root?**  
No. To guarantee the Root, set priority to zero by command `spanning-tree vlan 1 priority 0`.  


### PortFast, BPDU-Guard, BPDU-Filter, & RootGuard
 Features      | Purposes                                                         | Implementations                                                      | Practically Enable on Ports|
:-------------:|------------------------------------------------------------------|----------------------------------------------------------------------|----------------------------|
**PortFast**   | Save convergence time of _listening_ & _learning_ stages         | Start _forwarding_ immediately; if receiving BPDUs, disable PortFast.| Access ports |
**BPDU-Guard** | Against switches being connected to ports intended to end hosts  | Don't accept BPDUs, otherwise put the port into errdisable.          | Access ports along with PortFast |
**BPDU-Filter**| Avoid errdisable while achieving BPDU Guard purpose              | Don't receive & send BPDUs, and ignore recieved BPDU.                | Access ports along with PortFast |
**RootGuard**  | Prevent unwanted switches from becoming root bridge              | If receiving superior BPDUs, put the port into _root inconsistent_.  | Designated ports where root bridge must not appear |


### UplinkFast & BackboneFast
 Features        | Purposes                                                 | Implementations                                   | Practically Enable on Switches |
:---------------:|----------------------------------------------------------|----------------------------------------------------|--------------------------------|
[**UplinkFast**](https://www.cisco.com/c/en/us/support/docs/lan-switching/spanning-tree-protocol/10575-51.html) | Detect a direct link failure ASAP;</br>Save convergence time of _listening_ & _learning_ stages; | Convert nd-/al-ports to _forwarding_ immediately | Access switches with blocked _uplinks_* |
[**BackboneFast**](https://www.cisco.com/c/en/us/support/docs/lan-switching/spanning-tree-protocol/12014-18.html) | Detect an indirect link failure ASAP;</br>Save _max_age_ timer (20S); | If receiving inferior BPDUs, age out _max_age_ after _RLQ PDU_* test | All switches |

> - _Uplinks_: (aka. uplink group) On a given bridge, it consists of the root port and all blocked ports that are not self-looped, like non-designated port & alter port.
> - _RLQ PDU_: Root Link Query Protocol Data Unit. RLQ achieves a kind of ping for the root on a non-designated port and allowed to quickly confirm if the BPDU stored on a port is still valid or needs to be discarded.
