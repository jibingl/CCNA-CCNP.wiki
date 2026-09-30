# Locator/Identifier Separation Protocol

In traditional IP networking, an IP address acts as both an identifier (who the device is) and a locator (where the device is physically connected to the network).  
LISP splits those functions into two separate namespaces:
• Endpoint Identifier (EID): The IP address assigned to local hosts and devices. These are used for end-to-end connections and sockets, remaining unchanged even if the device moves to a different network.
• Routing Locator (RLOC): The globally routable IP address assigned to routers (specifically Egress Tunnel Routers, or ETRs). RLOCs are used to route and forward packets across the core network infrastructure.