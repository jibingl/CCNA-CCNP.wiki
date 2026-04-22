# IPsec VPN

### Protocols
Terms | RFC Doc | Full Names |
------|---------|------------|
**IKEv1** | [RFC 2409](https://datatracker.ietf.org/doc/html/rfc2409) | Internet Key Exchange |
**IKEv2** | [RFC 7296](https://datatracker.ietf.org/doc/html/rfc7296) | Internet Key Exchange Version 2 |
**ISAKMP**| [RFC 2408](https://datatracker.ietf.org/doc/html/rfc2408) | Internet Security Association and Key Management Protocol |

IKE protocol formerly is referred to as ISAKMP/Oakley. It negotiates IPsec parameters (aka. security associations (SAs)) between devices.  
 
### Operation Modes
Type               | ESP | AH |
-------------------|-----|----|
**Best Practice**  | Acceptable | Avoid |
**Cryptopgrahy**   | Encryption, Integrity, and Authentication | Integrity and Authentication |
**Hashing Packet** | exclude new IP header | include new IP header (Whole IP packet) |

Mode | ESP Encapsulation |
-----|-------------------|
Transport | `ip-header`:`ESP-header`:`Payload`:`ESP-tail`:`ESP-auth` |
Tunnel | `new-ip-header`:`ESP-header`:`ip-header`:`Payload`:`ESP-tail`:`ESP-auth` |

> 1. Only when `new-ip-header` and `ip-header` are the same, ***transport mode*** is available.  
> 2. `ESP-authn` is HMAC hash algorithm against the part from `ESP-header` to `ESP-tail`.

--------

## Site-to-Site IPsec VPN
![image](https://github.com/user-attachments/assets/17f73dff-d3a1-4697-992f-32e4269f68b1)

### The 5-Step Configuration
Below configurations are on both routers:  

1. Configure IKE Phase 1 for ISAKMP SA   
   Establish a management tunnel by choosing matching parameters (HAGLE) to define a **ISAKMP Policy** for both peers.  
   - **E**ncryption.
   - **A**uthentication: a Pre-Shared Key (PSK) or digital certificates.
   - Diffie-Hellman **G**roup: for secure key exchange. 
   - **H**ash/integrity.
   ```
   crypto isakmp policy 10                                         //"10" is a policy number that smaller is preferred
    encryption aes                                                 //Encryption algorithm
    authentication pre-share                                       //Authentication method
    group 16                                                       //Key-exchange algorithm

   crypto isakmp key cisco123 address 61.232.0.2                          //Set the pre-shared key (password)
   ```

2. Configure IKE Phase 2 for IPsec SA   
   Define how the actual data traffic will be protected within the tunnel by setting **IPsec Transform Set**: ESP or AH mode along with encryption & hash algorithms.
   ```
   crypto ipsec transform VPN-ESP-TS esp-aes 256 esp-sha256-hmac
   ```

3. Define "Interesting Traffic"  
   Create an Access Control List (ACL) to specify which local and remote subnets should be encrypted.
   ```
   ip access-list extend VPN permit ip 172.16.0.0 0.0.0.255 192.168.2.0 0.0.0.255       //The traffic meant to VPN
   ```
   > **Crucial**: These ACLs must be mirrored on each side (Site B’s is permit 192.168.2.0 to 172.16.0.0).

4. Create and bind Crypto Map  
   Combine all previous elements (ACL, peer IP address, and transform set) into a single Crypto Map.
   ```
   crypto map IPSec-SiteA_to_SiteB isakmp-ipsec
    set transform VPN-ESP-TS
    match address list VPN
    set peer 61.232.0.2
   ```
   Apply this crypto map to the outside (public-facing) interface.

5. Exempt VPN traffic from NAT  
   As NAT is happened before IPsec, the source IP of the traffic initiated from internal subnet will be translated to the outbound public IP, which causes a mismatch with the configured _match address_ (VPN interested traffic) and no IPsec encryption will happen. 

   - Exclude VPN traffic from the NAT translation in the router Site-A;  
   ![image](https://github.com/user-attachments/assets/93ba0e54-f4b7-444d-9a7e-58205ab89f4e)

   - Also, exclude VPN traffic from the router Site-B;  
   ![image](https://github.com/user-attachments/assets/16eabbb5-75ec-47c1-86e7-26f21e6279e4)

---------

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

---------

## Configuring Stateful Failover for IPsec on Cisco ASA

Configuring **stateful failover for IPsec VPN** on a **Cisco ASA (Adaptive Security Appliance)** ensures that VPN connections remain active when a failover occurs between primary and secondary ASAs in an **Active/Standby High Availability (HA) setup**.

### **Step 1: Configure ASA Failover**

Before enabling stateful IPsec failover, you must have a working **Active/Standby failover** setup. If you haven’t configured failover yet, follow these steps:

#### **1. Enable Failover on Both ASAs**

On the **Primary ASA**:

```cisco
failover
failover lan unit primary
failover lan interface FAILOVER GigabitEthernet0/1
failover link STATE GigabitEthernet0/2
failover interface ip FAILOVER 192.168.1.1 255.255.255.0 standby 192.168.1.2
failover interface ip STATE 192.168.2.1 255.255.255.0 standby 192.168.2.2
```

On the **Secondary ASA**:

```cisco
failover
failover lan unit secondary
failover lan interface FAILOVER GigabitEthernet0/1
failover link STATE GigabitEthernet0/2
failover interface ip FAILOVER 192.168.1.2 255.255.255.0 standby 192.168.1.1
failover interface ip STATE 192.168.2.2 255.255.255.0 standby 192.168.2.1
```

Make sure to **connect** the failover and stateful failover interfaces.

#### **2. Enable Stateful Failover**

To ensure VPN session persistence, enable stateful failover:

```cisco
failover replication http
failover replication enable
failover stateful failover
```

### **Step 2: Enable Stateful IPsec VPN Failover**

To ensure that **IPsec SAs, ISAKMP SAs, and IKEv2 sessions** fail over seamlessly:

#### **1. Enable IPsec Stateful Failover**

```cisco
crypto ikev1 enable failover
crypto ikev2 enable failover
failover stateful-sync enable
```

> **Explanation**:  
> - `crypto ikev1 enable failover` → Synchronizes IKEv1 sessions  
> - `crypto ikev2 enable failover` → Synchronizes IKEv2 sessions  
> - `failover stateful-sync enable` → Enables replication of VPN state information  

#### **2. Verify Stateful IPsec Failover Configuration**

To check if VPN sessions and failover settings are synchronized:

```cisco
show failover state
show failover
show vpn-sessiondb detail
show crypto isakmp sa
show crypto ikev2 sa
```

### **Step 3: Test Failover**

1. **Establish a VPN connection** (e.g., from a remote site or AnyConnect client).
2. **Manually trigger a failover**:
   
   ```cisco
   failover active
   ```

3. **Verify that the VPN session remains active**:
   
   ```cisco
   show vpn-sessiondb
   ```

If configured correctly, IPsec VPN sessions should persist without disconnecting when failover occurs.

### **Summary**

- **Failover must be stateful** (`failover stateful failover`).
- **Enable replication for IKEv1 and IKEv2 sessions** (`crypto ikev1 enable failover` and `crypto ikev2 enable failover`).
- **Test failover to ensure VPN session persistence**.

