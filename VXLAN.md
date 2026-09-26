# Virtual Extensible LAN (VXLAN)

VXLAN is a network encapsulation technique to extend VLAN over layer 3 network. It encapsulates an original layer 2 Ethernet frame within an UDP packet (over UDP port 4789, by default).

```
       +------------+-----------+--------+--------+----------------+-------------+
       |    New     |    New    |   UDP  | VXLAN  |    Original    |    New      |
       | Eth Header | IP Header | Header | Header | Ethernet Frame | Eth Trailer |
       +------------+-----------+--------+--------+----------------+-------------+
Bytes       14           20          8       24                           4
```
