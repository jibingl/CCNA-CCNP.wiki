

Send | Destination Port | Reply (path/dst) | OS
---|---|---|---
UDP packet | Start from 33434 and increase by 1 per UDP | Time Exceeded (TTL timeout) / Port Unreachable | IOS, Linux
Echo Request | None | Time Exceeded (TTL timeout) / Echo Reply | Windows