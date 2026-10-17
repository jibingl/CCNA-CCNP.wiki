# IP Service Level Agreement

## Configuration
To setup an IP SLA, define an **operation number** and an **operation type** (applications), and configure a **schedule** (start and stop) to activate.

```
! Define an IPSLA with operation # 1 and type of ICMP Echo
ip sla 1
 icmp-echo 1.1.1.1 source-interface Gig1

! Activate by configuring start time and lifetime
ip sla schedule 1 life forever start-time now
```
`show ip sla sumarry`

<img width="826" height="234" alt="image" src="https://github.com/user-attachments/assets/938d9d77-6d85-4d73-bb8e-dc0a3c4bed30" />

`show ip sla configuration 1`

<img width="816" height="663" alt="image" src="https://github.com/user-attachments/assets/9285b8bb-a12e-4db6-a85a-5d59173dc211" />

---

## Practical Use of IPSLA
Tracking an IPSLA (ping 1.1.1.1) state to log internet connectivity via syslog.

```
! Define a track of the IP SLA of ping 1.1.1.1
track 1 ip sla 1 reachability

! Configure an EEM applet to log internet connectivity via monitoring the track 1 state
event manager applet Monitor_Internet_Down
 event track 1 state down
 action 1 syslog priority critical msg "Critical: Tracking of internet access is down. Loss of internet connectivity."
event manager applet Monitor_Internet_Up
 event track 1 state up
 action 1 syslog priority notifications msg "Notification: Tracking of internet access is UP. Recovery of internet connectivity."
```
`show track`

<img width="519" height="236" alt="image" src="https://github.com/user-attachments/assets/d67e7f40-7b96-4375-8cf9-48712988ea14" />

`show event manager registered`

<img width="1294" height="250" alt="image" src="https://github.com/user-attachments/assets/65092da0-d7f1-43e7-96e9-6729414bd7d5" />

A syslog displayed on console

<img width="1388" height="111" alt="image" src="https://github.com/user-attachments/assets/60cdd4d3-c075-4a6a-a17d-f6b6bdb6eb7c" />

