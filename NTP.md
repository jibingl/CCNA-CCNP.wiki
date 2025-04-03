# Network Time Protocol
  --designed by David L. Mills.

## Stratum
NTP uses **stratum** to indicate the distance of a device to the reference clock. In other words, it shows how accurate a device's time is.  
Level | Clocks | AKA names |
------|--------|-----------|
Stratum 0 | Atomic clocks | Reference clock |
Stratum 1 | clocks connect to stratum 0 | Primary time servers |
Stratum 2 | clocks connect to stratum 1 | |
...(omit) |
Stratum 15| the last clocks level | |
Stratum 16| clock is unsynchronized (no-NTP)| |

> Notes: **Stratum 0** is reserved for atomic clocks. NTP servers cannot advertise themselves as **stratum 0**. A stratum field set to 0 in NTP packet indicates an unspecified stratum.  **Stratum 16** means no NTP configured.

## Configuration

![image](https://github.com/user-attachments/assets/cfe5dace-9067-4b2e-b7a9-4f98372a6dfe)


`ntp master [stratum-number<1-15>]` set a device as an internal NTP server. By defualt, the stratum-number of NTP master is 8.

`ntp server {ntp-server-ip/hostname}` set a NTP server for the localhost (client).


```
NTP-Master
----------
ip name-server 172.31.11.254
clock timezone cst -5

ntp server time.google.com
ntp server time2.google.com

ntp master
interface l0
ip address 172.16.0.1 255.255.255.0





R1
---
ip name-server 172.31.11.254
clock timezone cst -5

ntp server 172.16.0.1 source e0/0




R2
---
ip name-server 172.31.11.254
clock timezone cst -5

ntp server 172.16.0.1
```