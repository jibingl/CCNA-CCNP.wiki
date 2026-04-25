<html>
<body>
<!--StartFragment-->

Feature | IPsec (Internet Protocol Security) | IKE (Internet Key Exchange)
-- | -- | --
**Primary Role** | Protects **data packets** | Protects **management tunnel**
**Operation Layer** | Layer 3 to encrypt data | Application layer to facilitate SAs setup
**Main Protocols** | AH (Authentication Header) or ESP (Encapsulating Security Payload) | IKEv1 or IKEv2

<!--EndFragment-->
</body>
</html>

----------------

# IKE

IKE protocol formerly is referred to as ISAKMP/Oakley. It negotiates IPsec parameters (aka. security associations (SAs)) between devices.

|     | RFC Doc | Full Names |
------|---------|------------|
**IKEv1** | [RFC 2409](https://datatracker.ietf.org/doc/html/rfc2409) | Internet Key Exchange |
**IKEv2** | [RFC 7296](https://datatracker.ietf.org/doc/html/rfc7296) | Internet Key Exchange Version 2 |
**ISAKMP**| [RFC 2408](https://datatracker.ietf.org/doc/html/rfc2408) | Internet Security Association and Key Management Protocol |


<html>
<body>
<!--StartFragment-->

|  |IKEv2 | IKEv1
-- | -- | --
Protocol Establishment messages | 4 message | 6 message
EAP support | Yes (2 extra message) | No
Negotiation for Security Associations | 2 extra messages | 3 extra message
Run over UDP 500/4500 | Yes | Yes
NAT Traversal (NAT-T) | Yes | Yes
Retransmissions and acknowledgment functions | Yes | Yes
Provide identity protection, a DoS-protection mechanism, and Perfect Forward Secrecy (PFS) | Yes | Yes
Next Generation Ciphers Support | Yes | No

<!--EndFragment-->
</body>
</html>

--------------

# IPsec

### Operation Protocols
|                  | ESP | AH |
-------------------|-----|----|
**Best Practice**  | Acceptable | Avoid |
**Cryptopgrahy**   | Encryption, Integrity, and Authentication | Integrity and Authentication |
**Hashing Packet** | exclude new IP header | include new IP header (Whole IP packet) |

### Encapsulation Modes
Mode | ESP Encapsulation |
-----|-------------------|
Transport | `ip-header`:`ESP-header`:`Payload`:`ESP-tail`:`ESP-auth` |
Tunnel | `new-ip-header`:`ESP-header`:`ip-header`:`Payload`:`ESP-tail`:`ESP-auth` |

> 1. Only when `new-ip-header` and `ip-header` are the same, ***transport mode*** is available.  
> 2. `ESP-authn` is HMAC hash algorithm against the part from `ESP-header` to `ESP-tail`.

--------

## GRE over IPsec
IPsec doesn't support multicast and broadcast, so it can't be used on some protocols (like OSPF) to create VPN tunnel.
GRE creates tunnels like IPsec, but not encrypt the original packets. However, it supports multicast/broadcast.
GRE-over-IPsec combines the GRE's flexibility and IPsec's security.
```
     +---------------+------------+---Encrypted---------------------------+
     |               |            |+-----------+------------+------------+|
     | New Ip Header |IPSec Header|| IP Header | GRE Header |  IP Packet ||
     |               |            |+-----------+------------+------------+|
     +---------------+------------+---------------------------------------+
```
