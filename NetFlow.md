### A Flow Monitoring Setup
| | Component | Purpose
---|---|---
1 | **Flow exporter** | Aggregates packets into flows and exports **flow records** towards one or more flow collectors.
2 | **Flow collector** | Responsible for reception, storage and pre-processing of flow data received from a flow exporter.
3 | **Analysis application** | Analyzes received flow data in the context of intrusion detection or traffic profiling, for example.

### NetFlow Version Compatibility Matrix

Version | Description/Key Features | IPv4 | IPv6 | MPLS | Template-Based | Status
-- | -- | -- | -- | -- | -- | --
v1 | Original implementation | Yes | No | No | No | Obsolete
v5 | Fixed-format, industry standard | Yes | No | No | No | Legacy (Used)
v7 | Catalyst switch focus, similar to v5 | Yes | No | No | No | Obsolete
v8 | Router-based aggregation | Yes | No | No | No | Obsolete
v9 | Flexible NetFlow (FNF), template-based | Yes | Yes | Yes | Yes | Current
v10 | IPFIX (IETF Standard) | Yes | Yes | Yes | Yes | Current

-------------

## Cisco NetFlow 9.0

NetFlow Version 9 Export Packet
```
+---------------+------------------+--------------+--------+------------------+--------------+
| Packet Header | Template FlowSet | Data FlowSet | ...... | Template FlowSet | Data FlowSet |
+---------------+------------------+--------------+--------+------------------+--------------+
```
Packet Header Format
```
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|         Version (0x0009)      |      Count (total flowsets)   |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                     System Uptime (since booted)              |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                     UNIX Seconds (since 1-1-1970)             |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                        Package Sequence                       |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                           Source ID                           |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```
Packet FlowSet Format
```
        Template & Data FlowSet                                       Example FlowSet

    0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5                            0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+     start_of_template    +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |       FlowSet ID = 0 (0~255)  |                          |        FlowSet ID = 0         |
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+                          +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |       Length (this flowset)   |                          |       Length = 20 bytes       |
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+                          +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |       Template ID (>255)      |                          |       Template ID = 256       |
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+                          +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |       Field Count             |                          |       Field Count = 3         |
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+                          +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |       Field 1 Type            |                          |     IPv4_SRCADDR (0x0008)     |
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+                          +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |       Field 1 Length          |                          |           Length = 4          |
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+                          +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |       Field 2 Type            |                          |     IPv4_DSTADDR (0x000C)     |
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+                          +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |           ......              |                          |           Length = 4          |
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+                          +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |       Field n Type            |                          |     IPv4_NEX_HOP (0x000E)     |
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+                          +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |       Field n Length          |                          |           Length = 4          |
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+      start_of_data       +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |     FlowSet ID = template_id  |                          |       FlowSet ID = 256        |
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+                          +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |       Length (this flowset)   |                          |        Length = 28 bytes      |
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+                          +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |     Record 1 - Field 1 value  |                          |                               |
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+                          |         192.168.1.10          |      Field 1
   |            ......             |                          |                               |
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+                          +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |     Record 1 - Field n value  |                          |                               |
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+                          |         172.16.0.100          |      Field 2
   |     Record 2 - Field 1 value  |                          |                               |
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+                          +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |            ......             |                          |                               |
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+                          |         192.168.1.1           |      Field 3
   |     Record 2 - Field n value  |                          |                               |
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+                          +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

### 7 Pre-defined Key Fields of NetFlow
(If one field is different, a new flow is created in the flow cache.)
   - Source IP address
   - Destination IP address
   - Source port number
   - Destination port number
   - Layer 3 protocol type (ex. TCP, UDP)
   - Type of service (ToS)
   - Input/Ingress interface

### Flexible NetFlow
- Define custom fields other than the 7 key fields.
- Uses multiple flow monitors on the same traffic.
- Multiple flow policies separate data outputs.

### NSEL
**NetFlow Secure Event Logging (NSEL)** is a stateful, event-based tracking method used to monitor network traffic.
- Stateful Tracking: NSEL tracks the entire lifecycle of a flow, from creation to teardown.
- Event Driven: It logs critical events - flow-create, flow-teardown, and flow-denied.
- Bidirectional Flows: Treats bidirectional traffic as a single flow.


## Network Monitoring
<table border="1" cellspacing="0" cellpadding="5">
    <tr>
        <th>Feature</th>
        <th>NetFlow</th>
        <th>Port Mirroring</th>
        <th>SNMPv3</th>
    </tr>
    <tr>
        <td><strong>Data Captured</strong></td>
        <td>Flow metadata (headers, statistics)</td>
        <td>Full packet contents</td>
        <td>Device statistics (CPU, memory, interface status, traffic counters)</td>
    </tr>
    <tr>
        <td><strong>Overhead</strong></td>
        <td>Low</td>
        <td>High</td>
        <td>Very low</td>
    </tr>
    <tr>
        <td><strong>Use Case</strong></td>
        <td>Traffic analytics, security monitoring</td>
        <td>Deep packet inspection, troubleshooting</td>
        <td>Network performance monitoring, device health checks</td>
    </tr>
    <tr>
        <td><strong>Scalability</strong></td>
        <td>High (aggregated data)</td>
        <td>Low (raw packet capture)</td>
        <td>Very high (only periodic polling data)</td>
    </tr>
    <tr>
        <td><strong>Real-Time Monitoring</strong></td>
        <td>Yes, but metadata only</td>
        <td>Yes, with full packet details</td>
        <td>No (polling-based, interval-driven)</td>
    </tr>
    <tr>
        <td><strong>Security</strong></td>
        <td>Can use authentication & encryption (IPFIX)</td>
        <td>No built-in security (plain text packets)</td>
        <td>Strong authentication & encryption (AES, SHA)</td>
    </tr>
    <tr>
        <td><strong>Resource Consumption</strong></td>
        <td>Moderate (some processing on routers/switches)</td>
        <td>High (mirroring impacts switch performance)</td>
        <td>Very low (only SNMP agent processing)</td>
    </tr>
</table>
