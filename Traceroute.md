

Send | Destination Port | Reply (on-path/destination) | OS
---|---|---|---
UDP packet | Start from 33434 and increase by 1 per UDP | Time Exceeded (TTL timeout) / Port Unreachable | IOS, Linux
Echo Request | None | Time Exceeded (TTL timeout) / Echo Reply | Windows