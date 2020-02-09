### ESXi Deployment

Server configuration:
- Group name: SYS350-02-ESX.cyber.local
- IP address: 192.168.3.68
- Default Gateway: 192.168.3.250
- DNS: 192.168.4.2

Installation Issues & Notes:
- Group 2 was unable to reach the vCenter login page because the IP addresses of the first 3 groups were not configured correctly.  These were working once the servers were setup in the rack.
- Disable IPv6  in network manager to increase connection speed 
- Make sure all VLAN ports are enabled for easier server rack install

