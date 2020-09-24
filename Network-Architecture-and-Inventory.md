### Network Architecture
![Full Network Diagram-Class](https://user-images.githubusercontent.com/56193455/94095843-8c892d00-fdf0-11ea-887d-78d28e70716c.jpg)


### Network Inventory
| System | Network | IP Address | Notes |
|---|---|---|---|
| super-ipmi8 | FOSTER | 192.168.3.33 | Milestone 1 |
| super8 | FOSTER | 192.168.3.18 | ESXi Server  |
| 480-fw8 | FOSTER | 192.168.3.48 |   |
|   | 480-WAN | 10.0.17.2 |   |
| xubuntu-wan | 480-WAN | 10.0.17.100 |  |
| vCenter | 480-WAN | 10.0.17.3 | Milestone 3 |
| dc8 | 480-WAN | 10.0.17.4 | AD, DNS, DHCP |
| WAN DHCP | 480-WAN | 10.0.17.101 - 10.0.17.150 | WAN DHCP Scope |