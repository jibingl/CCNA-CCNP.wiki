| Triple A | Known as
---|---
Authentication | Check credentials
Authorization | Check privileges
Accounting | Logging

## Protocols

|  | Ports | Use Case
---|---|---
**RADIUS** | UDP 1812/1813 | Encrypt passwords only | Network access control
**TACACS+** | TCP 49 | Encrypt all packages | 

----------

## RADIUS
### Application of RADIUS

| Feature          | Windows (NPS)                  | Linux (FreeRADIUS)             |
|------------------|--------------------------------|-------------------------------|
| Platform         | Windows Server only            | Most Linux distributions       |
| GUI              | Yes                            | No (CLI + config files)        |
| AD Integration   | Native                         | Possible (requires setup)      |
| Customizability  | Limited                        | Very high                     |
| Resource Usage   | Moderate to high               | Lightweight                    |
| Licensing        | Requires Windows Server license | Free (open-source)             |
| Use Case Fit     | Enterprise with AD             | ISP, universities, cloud, etc. |