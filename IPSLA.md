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
<img width="826" height="234" alt="image" src="https://github.com/user-attachments/assets/938d9d77-6d85-4d73-bb8e-dc0a3c4bed30" />

<img width="816" height="663" alt="image" src="https://github.com/user-attachments/assets/9285b8bb-a12e-4db6-a85a-5d59173dc211" />

---

## Track IPSLA
