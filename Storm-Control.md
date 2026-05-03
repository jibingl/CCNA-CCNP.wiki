- Secure layer 2 to protect from DoS attack and STP failure
- Monitor unicast, multicast and/or broadcast
- Configure rising/falling thresholds (Percentage/s, Byte/s or Packet/s) on interfaces
- Shutdown interface and/or generate a SNMP trap

#### Commands
```
storm-control {broadcast | multicast | unicast} {level <0.00 - 100.00> | pps <pps-value> | bps <bps-value>}
```
> Level means a percentage %