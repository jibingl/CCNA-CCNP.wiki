# 802.1AE
MACsec is an IEEE standard (**802.1AE**) that provides hardware-based, hop-by-hop encryption and security at the Layer 2.

## 802.1AE Tagging
**802.1AE Frame**
```
<---------------------------- Authenticated ----------------------------->
                                   <----------- Encrypted --------------->
+-------+-------+------------------+-------+-------+-------+-------------+-------+-------+
| D_MAC | S_MAC |  802.1AE Header  | 802.1Q|  CMD  | ETYPE |   Payload   |  ICV  |  CRC  |
+-------+-------+------------------+-------+-------+-------+-------------+-------+-------+
```
> - Frames are encrypted and protected with an integrity check value (ICV)
> - No impact to IP MTU/Fragmentation
> - L2 Frame MTU Impact*: ~ 40 bytes = less than baby giant frame (~1600 bytes with 1552 bytes MTU)

**802.1AE Header**
```
+------------------+--------+--------+---------------+---------------+
| MACsec EtherType | TCI/AN |   SL   | Packet Number | SCI(optional) |
+------------------+--------+--------+---------------+---------------+
       0x88e5
```
> MACsec Ethertype is 0x88e5



<img width="927" height="454" alt="image" src="https://github.com/user-attachments/assets/4212f1e5-29ed-4903-98d1-8a28aea63449" />


## MACsec Key Agreement
The MACsec Key Agreement (MKA) Protocol provides the required session keys and manages the required encryption keys. 