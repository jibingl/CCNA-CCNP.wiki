[Cisco resource - Next Generation Cryptography](https://sec.cloudapps.cisco.com/security/center/resources/next_generation_cryptography)

## Encryption Algorithms

<table>
  <tr>
    <th>  </th>
    <th>DES</th>
    <th>3DES</th>
    <th>AES</th>
    <th>RC4</th>
    <th>RSA</th>
    <th>DSA</th>
    <th>DH</th>
    <th>ECDH</th>
    <th>ECDSA</th>
  </tr>
  <tr align = "center">
    <th align = "left">Algorithm Category</th>
    <td colspan="4">Symmetric Key</td>
    <td colspan="5">Asymmetric Key (Public Key)</td>
  </tr>
  <tr align = "center">
    <th align = "left">Cipher Type</th>
    <td colspan="3">Block cipher</td>
    <td>Stream cipher</td>
    <td colspan="5"> </td>
  </tr>
  <tr align = "center">
    <th align = "left">Cipher/Key Size (bits)</th>
    <td>64 (56)</td>
    <td>112 or 168</td>
    <td>128, 192 or 256</td>
    <td>1-2048</td>
    <td colspan="3">1024, 2048, 4096...</td>
    <td colspan="2">224, 256, 384, 521 ...</td>
  </tr>
  <tr align = "center">
    <th align = "left">Data Block Size (bits)</th>
    <td>64</td>
    <td>64</td>
    <td>128</td>
    <td> </td>
    <td colspan="5"></td>
  </tr>
  <tr align = "center">
    <th align = "left">Mathematics</th>
    <td colspan="4">Boolean</td>
    <td>Factoring large prime numbers</td>
    <td colspan="2">Discrete logarithm</td>
    <td colspan="2">Elliptic curve</td>
  </tr>
  <tr align = "center">
    <th align = "left">Implementation</th>
    <td colspan="4">Mass/Bulk data encryption</td>
    <td>PKI-Certificate</td>
    <td>Digital signature</td>
    <td colspan="2">Key exchange</td>
    <td>Digital signature</td>
  </tr>
</table>


## Hash Algorithms

| | Hash | HMAC |
--|------|------|
**Function** | Hash(Message) | Hash(Message + Pre-shared Secret Key) |
**Cons/Pros** | Vulnerable to MITM attack | Insert a pre-shared secret key into the hashing process |
**Applications** | Integrity check | Integrity, authentication, & certificates |
> HMAC - Hashed Message Authentication Code

## Authenticated Encryption (AE)
Combining **symmetric encryption** and **hash algorithm** to achieve both data encryption and authentication/integrity at a time.  
**AEAD** - Add "associated data" (AD) to AE. AD remains unencrypted but integrity-protected. A typical example of AD is the destination routing information (IP address) of a network packet.  
