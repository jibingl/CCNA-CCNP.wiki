## Range
Layer | Address Range | Notes
---|---|---
IPv4 | 224.0.0.0 - 239.255.255.255 | The first 3-bit is 111.
MAC | 01:00:5E:00:00:00 - 01:00:5E:7F:FF:FF | The lower 4-bit of the first byte is 1;<br>The 25th bit is 0.

Designation | Multicast Address Range
---|---
Local network control | 224.0.0.0/24
Internetwork control | 224.0.1.0/24
Ad hoc | 224.0.2.0 - 224.0.255.255<br>224.3.0.0 - 224.4.255.255<br>233.252.0.0 - 233.255.255.255
Source Specific Multicast | 232.0.0.0/8
GLOP | 233.0.0.0 - 233.251.255.255
Private usage | 239.0.0.0/8
> Private usage is like private IPv4 addresses, 192.168.0.0/16.

## Well-known Addresses

<table>
  <tr>
    <th colspan=2>Multicast IP</th>
    <th colspan=2>Multicast MAC</th>
    <th>Multicast Group</th>
  </tr>
  <tr>
    <td rowspan=10>224.0.0</td>
    <td>.1</td>
    <td rowspan=13>01:00:5E</td>
    <td>00:00:01</td>
    <td>All hosts</td>
  </tr>
  <tr>
    <td>.2</td>
    <td>00:00:02</td>
    <td>All routers</td>
  </tr>
  <tr>
    <td>.5</td>
    <td>00:00:05</td>
    <td>All OSPF routers</td>
  </tr>
  <tr>
    <td>.6</td>
    <td>00:00:06</td>
    <td>All OSPF DRs</td>
  </tr>
  <tr>
    <td>.9</td>
    <td>00:00:09</td>
    <td>All RIPv2 routers</td>
  </tr>
  <tr>
    <td>.10</td>
    <td>00:00:10</td>
    <td>All EIGRP routers</td>
  </tr>
  <tr>
    <td>.13</td>
    <td>00:00:13</td>
    <td>All PIM routers</td>
  </tr>
  <tr>
    <td>.18</td>
    <td>00:00:18</td>
    <td>VRRP</td>
  </tr>
  <tr>
    <td>.22</td>
    <td>00:00:22</td>
    <td>IGMPv3</td>
  </tr>
  <tr>
    <td>.102</td>
    <td>00:00:102</td>
    <td>HSRPv2 and GLBP</td>
  </tr>
  <tr>
    <td rowspan=3>224.0.1</td>
    <td>.1</td>
    <td>00:00:1</td>
    <td>NTP</td>
  </tr>
  <tr>
    <td>.39</td>
    <td>00:00:39</td>
    <td>Cisco-RP-Announce</td>
  </tr>
  <tr>
    <td>.40</td>
    <td>00:00:40</td>
    <td>Cisco-RP-Discovery</td>
  </tr>
</table>

Multicast IP | Multicast MAC | Description
---|---|---
224.0.0.1 | 01:00:5E:00:00:01 | All hosts
224.0.0.2 | 01:00:5E:00:00:02 | All routers
224.0.0.5 | 01:00:5E:00:00:05 | All OSPF routers
224.0.0.6 | 01:00:5E:00:00:06 | All OSPF DRs
224.0.0.9 | 01:00:5E:00:00:09 | All RIPv2 routers
224.0.0.10 | 01:00:5E:00:00:10 | All EIGRP routers
224.0.0.13 | 01:00:5E:00:00:13 | All PIM routers
224.0.0.18 | 01:00:5E:00:00:18 | VRRP
224.0.0.22 | 01:00:5E:00:00:22 | IGMPv3
224.0.0.102 | 01:00:5E:00:00:102 | HSRPv2 and GLBP
224.0.1.1 | 01:00:5E:00:01:01 | NTP
224.0.1.39 | 01:00:5E:00:01:39 | Cisco-RP-Announce
224.0.1.40 | 01:00:5E:00:01:40 | Cisco-RP-Discovery
> The lower 23 bits of multicast MAC address are copied from the lower 23 bits of multicast IP.