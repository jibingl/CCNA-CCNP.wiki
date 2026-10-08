## Addresses

### Range
Layer | Address Range | Notes
---|---|---
Layer 3 | 224.0.0.0 - 239.255.255.255 | The first 4-bit is 1110.
Layer 2 | 01:00:5E:00:00:00 - 01:00:5E:7F:FF:FF | The lower 4-bit of the first byte is 1;<br>The 25th bit is 0.

Designation | Multicast Address Range
---|---
Local network control | 224.0.0.0/24
Internetwork control | 224.0.1.0/24
Ad hoc | 224.0.2.0 - 224.0.255.255<br>224.3.0.0 - 224.4.255.255<br>233.252.0.0 - 233.255.255.255
Source Specific Multicast | 232.0.0.0/8
GLOP | 233.0.0.0 - 233.251.255.255
Private usage | 239.0.0.0/8
> Private usage is like private IPv4 addresses, 192.168.0.0/16.

### Well-known Addresses
A multicast IP maps to a multicast MAC: The lower 23 bits of multicast MAC address are copied from the lower 23 bits of multicast IP.

<table>
  <tr>
    <th colspan=2>Multicast IP</th>
    <th colspan=2>Multicast MAC</th>
    <th>Multicast Group</th>
  </tr>
  <tr>
    <td rowspan=10>224.0.0</td>
    <td>.1</td>
    <td rowspan=13>01:00:5E:00:00</td>
    <td>:01</td>
    <td>All hosts</td>
  </tr>
  <tr>
    <td>.2</td>
    <td>:02</td>
    <td>All routers</td>
  </tr>
  <tr>
    <td>.5</td>
    <td>:05</td>
    <td>All OSPF routers</td>
  </tr>
  <tr>
    <td>.6</td>
    <td>:06</td>
    <td>All OSPF DRs</td>
  </tr>
  <tr>
    <td>.9</td>
    <td>:09</td>
    <td>All RIPv2 routers</td>
  </tr>
  <tr>
    <td>.10</td>
    <td>:10</td>
    <td>All EIGRP routers</td>
  </tr>
  <tr>
    <td>.13</td>
    <td>:13</td>
    <td>All PIM routers</td>
  </tr>
  <tr>
    <td>.18</td>
    <td>:18</td>
    <td>VRRP</td>
  </tr>
  <tr>
    <td>.22</td>
    <td>:22</td>
    <td>IGMPv3</td>
  </tr>
  <tr>
    <td>.102</td>
    <td>:66</td>
    <td>HSRPv2 and GLBP</td>
  </tr>
  <tr>
    <td rowspan=3>224.0.1</td>
    <td>.1</td>
    <td>:1</td>
    <td>NTP</td>
  </tr>
  <tr>
    <td>.39</td>
    <td>:39</td>
    <td>Cisco-RP-Announce</td>
  </tr>
  <tr>
    <td>.40</td>
    <td>:40</td>
    <td>Cisco-RP-Discovery</td>
  </tr>
</table>

----

## Protocols

### [IGMP](https://github.com/jibingl/CCNA-CCNP/wiki/IGMP)

### [PIM](https://github.com/jibingl/CCNA-CCNP/wiki/PIM)
