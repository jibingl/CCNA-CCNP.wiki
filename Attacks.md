
## Network Attacks

<table>
  <tr>
    <th>Categories</th>
    <th>Attack Name</th>
    <th>Depictions/Characteristics</th>
  </tr>
  <tr>
    <th align="center" rowspan="6">DoS/DDoS</th>
    <td>SYN Flood</td>
    <td>Withholds the client's <b>ACK</b> packet during TCP's three-way handshake</td>
  </tr>
  <tr>
    <td>Reflected DoS</td>
    <td>Spoofs the victim's IP address and triggers third-party servers to direct <b>SYN/ACK</b> and open connections with the victim's devices</td>
  </tr>
  <tr>
    <td>DNS Amplification</td>
    <td>Passes an argument such as “ANY” in DNS queries in order to receive the largest response possible</td>
  </tr>
  <tr>
    <td>NTP Amplification</td>
    <td>Exploits a NTP server's <code>monlist</code> command by sending <code>REQ_MON_GETLIST</code> or <code>REQ_MON_GETLIST_1</code> requests</td>
  </tr>
  <tr>
    <td>Tear Drop</td>
    <td>Sends oversized or malformed echo request packets to a target system which will be crashed when resembling the oversized packets.</td>
  </tr>
  <tr>
    <td>Ping to Death</td>
    <td>The attacker sends overlapping fragmented packets with incorrect offsets. The target system tries to reassemble them but fails, causing crashes or instability.</td>
  </tr>
  
  <tr>
    <th align="center">On-Path<br>(MitM)</th>
    <td align = "left">ARP Poisoning</td>
    <td>Broadcasts unsolicited ARP reply packets to poison victim's host ARP cache table</td>
  </tr>
  
  <tr>
    <th align="center" rowspan="3">Naming Service attacks</th>
    <td>DNS Client Cache Poisoning</td>
    <td>Corrupt the <b>hosts</b> file's content</td>
  </tr>
  <tr>
    <td>DNS Server Cache Poisoning</td>
    <td>Corrupts the records held by the DNS server</td>
  </tr>
  <tr>
    <td>DNS-Based On-Path attack</td>
    <td>ARP poisoning, then masquerades as an authoritative name server to respond to DNS queries</td>
  </tr>
  
  <tr>
    <th align="center" rowspan="3">Wireless attacks</th>
    <td>Rogue Access Points</td>
    <td>Installed AP without authorization, whether with malicious intent or not</td>
  </tr>
  <tr>
    <td>Evil Twin</td>
    <td>Unauthorized AP masquerades as a legitimate one <br>Same or similar SSID or DoS/Poisoning the genuine AP</td>
  </tr>
    <tr>
    <td>Wireless Replay</td>
    <td>Capture the hashes used when a wireless station associates with an access point, then offline brute force and dictionary cracking</td>
  </tr>
  
  <tr>
    <th align="center" rowspan="2">Wireless DoS</th>
    <td>DoS AP</td>
    <td>Prevent clients from connecting to the legitimate access point</td>
  </tr>
  <tr>
    <td>Disassociation attack</td>
    <td>DoS wireless client by spoofing disassociation notifications to cause clients to be disconnected from the network.</td>
  </tr>
</table>


## Password & Cryptography Attacks

<table>
  <tr>
    <th>Categories</th>
    <th>Attack Name</th>
    <th>Depictions/Characteristics</th>
  </tr>
  <tr>
    <th align="center" rowspan="6">Password attacks</th>
    <td>Online Password attack</td>
    <td>Interacting with the authentication system</td>
  </tr>
  <tr>
    <td>Offline Password attack</td>
    <td>Offline cracks hashes from password-storing files (<b>%SystemRoot%\System32\config\SAM; %SystemRoot%\NTDS\NTDS.DIT; /etc/shadow</b>)</td>
  </tr>
  <tr>
    <td>Brute Force</td>
    <td>Attempts every possible combination in the output space</td>
  </tr>
  <tr>
    <td>Dictionary</td>
    <td>A dictionary of hash values from possible passwords</td>
  </tr>
  <tr>
    <td>Password Spraying</td>
    <td>Chooses one or more common passwords (for example, password or 123456 ) and tries them in conjunction with multiple usernames.</td>
  </tr>
  <tr>
    <td>Credential Replay</td>
    <td>Uses a captured authentication token to start an unauthorized session without having to discover the plaintext password.</td>
  </tr>
   
  <tr>
    <th align="center" rowspan="3">Cryptographic attacks</th>
    <td>Downgrade</td>
    <td>Force to use a lower specification protocol with weaker ciphers and key lengths</td>
  </tr>
  <tr>
    <td>Collision</td>
    <td>Same hashing digest value for two different inputs. (Forge a digital signature)</td>
  </tr>
  <tr>
    <td>Birthday attack</td>
    <td>Brute force a same hashing value for two different inputs</td>
  </tr>
</table>


## Application Attacks

<table>
  <tr>
    <th>Categories</th>
    <th>Attack Name</th>
    <th>Depictions/Characteristics</th>
  </tr>
  <tr>
    <th align="center" rowspan="2">Privilege Escalation</th>
    <td>Vertical privilege escalation</td>
    <td>Higher permissions</td>
  </tr>
  <tr>
    <td>Horizontal privilege escalation</td>
    <td>Multiple users' permissions</td>
  </tr>

  <tr>
    <th align="center" rowspan="2">Replay attack</th>
    <td>Session Sniffing</td>
    <td>Capture cookies by sniffing network traffic via an on-path attack <br>re-establish a session</td>
  </tr>
  <tr>
    <td>Session Prediction</td>
    <td>Identifies possible weaknesses in the generation of tokens <br>establish a session</td>
  </tr>

  <tr>
    <th align="center" rowspan="2">Forgery attack</th>
    <td>Cross-Site Request Forgery (CSRF)</td>
    <td>Hijack the session <br>Take advantage of a user's legitimate session</td>
  </tr>
  <tr>
    <td>Server-Side Request Forgery (SSRF)</td>
    <td>Hijack the session <br>Take advantage of a server's trust relationship with another servers</td>
  </tr>

  <tr>
    <th align="center" rowspan="5">Injection attack</th>
    <td>XML Injection</td>
    <td>Input validation vulnerability</td>
  </tr>
  <tr>
    <td>LDAP Injection</td>
    <td>Input validation vulnerability; input an always <b>Ture</b> parameter</td>
  </tr>
  <tr>
    <td>Directory Traversal</td>
    <td>Request a file out of the web server's root directory by using <code>../</code></td>
  </tr>
  <tr>
    <td>Canonicalization attack</td>
    <td>Disguise URL request in encoded version</td>
  </tr>
  <tr>
    <td>Command Injection</td>
    <td>Cause the server to run OS shell commands</td>
  </tr>
</table>