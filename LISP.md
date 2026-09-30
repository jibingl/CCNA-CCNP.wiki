# Locator/Identifier Separation Protocol

In traditional IP networking, an IP address acts as both an identifier (who the device is) and a locator (where the device is physically connected to the network).  
LISP splits those functions into two separate namespaces:
- Endpoint Identifier (EID): The IP address assigned to local hosts and devices. These are used for end-to-end connections and sockets, remaining unchanged even if the device moves to a different network.
- Routing Locator (RLOC): The globally routable IP address assigned to routers (specifically Egress Tunnel Routers, or ETRs). RLOCs are used to route and forward packets across the core network infrastructure.

### Architecture and Traffic Flow
```
                         /----------------\
                         |     Mapping    |
                         |     System     |
                        .|                |-
                       ` \----------------/ `.
                     ,`                       \
                    /                          `.
                  ,'         _,..-..,,           ',
                 /         -`         `-,          \
               .'        ,'              \          `,
               `        '                 \           '
           +-----+     |                   | RLOC_B1+-----+
    HostA  |     |    |        RLOC         |-------|     |  HostB
    EID_A--|ITR_A|----|        Space        |       |ETR_B|--EID_B
           |     | RLOC_A1                  |-------|     |
           +-----+     |                   | RLOC_B2+-----+
                        ,                 /
                         \               /
                          `',         ,-`
                             ``''-''``
     LISP Site (Edge)           Core              LISP Site (Edge)
```
1. HostA retrieves the EID_B of HostB, typically querying the DNS and obtaining an A or AAAA record. Then, it generates an IP packet as in the Internet. The packet has source address EID_A and destination address EID_B.
2. The packet is forwarded towards ITR_A in the LISP site using standard intra-domain mechanisms.
3. ITR_A, upon receiving the packet, queries the Mapping System to retrieve the Locator of ETR_B that is servicing HostB's EID_B. In order to do so, it uses a LISP control message called Map-Request. The message contains EID_B as the lookup key. In turn, it receives another LISP control message called Map-Reply. The message contains two Locators: RLOC_B1 and RLOC_B2. It also contains TE policies: priority and weight per Locator. Note that a Map-Reply can contain more Locators if needed. ITR_A can cache the mapping in local storage to speed up forwarding of subsequent packets.
4. ITR_A encapsulates the packet towards RLOC_B1 (chosen according to the priorities/weights specified in the mapping). The packet contains two IP headers. The outer header has RLOC_A1 as source and RLOC_B1 as destination. The inner original header has EID_A as source and EID_B as destination. Furthermore, ITR_A adds a LISP header.
5. The encapsulated packet is forwarded over the interconnecting core as a normal IP packet, making the EID invisible from the core.
6. Upon reception of the encapsulated packet by ETR_B, it decapsulates the packet and forwards it to HostB.