# Cisco ASA and FTD

## ASA

ASA Deployment Mode | ASA Interface Mode
---|---
Routed | Routed
Transport | Switched (BVI)

#### Routed Deployment
```
                                 .------- Inside
                61.202.20.2     /      192.168.0.0/24
 Internet -------Outside-- ( ASA ) 
                                \      10.10.0.0/24
                                 `------- DMZ
```
#### Transport Deployment
```
                61.202.20.2                    192.168.0.0/24
 Internet --------Outside-- ( Router ) ---Inside--- ( ASA ) --- Hosts

```

## FTD

FTD Interface Mode | FTD Deployment Mode
---|---
Routed | Routed
Switched (BVI) | Transport
Inline Pair | Routed or Transport
Inline Pair with Tap | Routed or Transport
Passive | Routed or Transport
Passive (ERSPAN) | Routed