# Register Code of Cisco Switches
The register code of a Cisco switch is an 16-bit value used to control the switch behavior during booting process.

### Common Values

Values | Boot From | Boot into | Notes |
-------|-----------|-----------|-------|
0x2102 | Image stored in flash memory | Configuration mode | Default value |
0x2142 | *None* | ROM monitor mode | Bypass startup configuration | 
0x2100 | 1st image found in flash memory | Configuration mode |
0x2101 | 2nd image found in flash memory | Configuration mode |
0x210F | A TFTP server | Configuration mode |
0x2111 | A network boot program (such as BOOTP or DHCP) | Configuration mode |

### How to Config
From congifuration mode:  
```
SW1(config)#config-register 0x2100
SW1(config)#end
SW1#show version
SW1#write memory
```
From ROM monitor mode:  
This is a way to baypass devices authentication. Normally it is for reset the forgotten passwords.
```
rommon1>confreg 0x2142
rommon1>set
rommon1>reset
```


# Troubleshooting Error Disabled Ports

## Causes of Errdisable
Possible Reasons | Practical Examples |
-----------------|--------------------|
Duplex mismatch
Port channel misconfiguration
BPDU guard violation | Connect a new switch to a port with `bpdu guard` enabled
UniDirectional Link Detection (UDLD) condition
Late-collision detection
Link-flap detection
Security violation
Port Aggregation Protocol (PAgP) flap
Layer 2 Tunneling Protocol (L2TP) guard
DHCP snooping rate-limit
Incorrect GBIC / Small Form-Factor Pluggable (SFP) module or cable
Address Resolution Protocol (ARP) inspection
Inline power

## Commands for Errdisable
Categories | Usages | Commands Example |
-----------|-------|------------------|
Troubleshoot | Check ports status for errdisable | `show interfaces status` |
Troubleshoot | Check the reason caused the errdiable on a port | `show interfaces g1/0/1 status err-disabled` |
Configure | Display errdisable settings | `show errdisable detect` |
Configure | Disable error-disable detection | `no errdisable detect cause` |
