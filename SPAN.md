**Switched Port Analyzer (SPAN)**, or port mirroring, is a feature on managed network switches that copies traffic from specific source ports or VLANs and sends it to a destination port for monitoring, troubleshooting, or security analysis.

<img width="900" alt="diagram_depicting_span" src="https://github.com/user-attachments/assets/c34653d2-ed9a-452a-909e-dcf9aad27b2a" />

(learningnetwork.cisco.com)

Terminology | Description
---|---
Source (SPAN) port | A port that is monitored by SPAN feature.
Source (SPAN) VLAN | A VLAN whose traffic is monitored by SPAN feature.
Destination (SPAN) port | A port which monitored traffic destine to, usually where a network analyzer is connected.
Reflector Port | A port that copies monitored packages to a designated RSPAN VLAN which then transfers the traffic to the remote destination port.
Monitor port | A monitor port is also a destination SPAN port in Catalyst 2900XL/3500XL/2950 terminology.
Local SPAN | The SPAN feature is local when the monitored source ports are all located on the same switch as the destination port.
Remote SPAN (RSPAN) | Some source ports are not located on the same switch as the destination port.

## Configuration
