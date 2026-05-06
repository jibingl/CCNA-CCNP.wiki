## NetFlow Version Compatibility Matrix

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

A typical flow monitoring setup (using NetFlow) consists of three main components:
- Flow exporter: aggregates packets into flows and exports flow records towards one or more flow collectors.
- Flow collector: responsible for reception, storage and pre-processing of flow data received from a flow exporter.
- Analysis application: analyzes received flow data in the context of intrusion detection or traffic profiling, for example.

### Best Practice / Highlights
1. NetFlow is based on 7 key fields: (If one field is different, a new flow is created in the flow cache.)
   - Source IP address
   - Destination IP address
   - Source port number
   - Destination port number
   - Layer 3 protocol type (ex. TCP, UDP)
   - ToS (type of service) byte
   - Input logical interface
2. It is best practice to use a NetFlow “source interface” that would never go down such as a loopback interface.

### Flexible NetFlow
- Define custom fields other than the 7 key fields.
- Uses multiple flow monitors on the same traffic.
- Multiple flow policies separate data outputs.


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
