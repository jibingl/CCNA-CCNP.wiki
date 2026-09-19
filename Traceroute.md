
Send | Destination Port | Reply (on-path/destination) | OS
---|---|---|---
UDP packet | Start from 33434 and increase by 1 per UDP | Time Exceeded (TTL timeout) / Port Unreachable | IOS, Linux
Echo Request | None | Time Exceeded (TTL timeout) / Echo Reply | Windows

---

### Example
`tracert 1.1.1.1` from Windows host `10.3.3.172`

<img width="600" alt="image" src="https://github.com/user-attachments/assets/87ce228c-cfe4-4d46-a121-08a04d4b7723" />


Packets of send message and reply message on the path:

<img width="950" alt="image" src="https://github.com/user-attachments/assets/952ce0f6-810b-45d0-a203-4f2de04b39e8" />


Packets of reply message from the destination `1.1.1.1`:

<img width="950" alt="image" src="https://github.com/user-attachments/assets/a03c5ee9-7b67-44a1-816f-ce7d0ecc8b76" />
