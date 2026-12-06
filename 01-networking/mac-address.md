# MAC Address

## Core Concept:
- MAC stands for Media Access Control.
- MAC address is a hardware level address associated with the device's network interface.
- MAC address can de different for each network interface i.e. a laptop can have a MAC address for its Wi-Fi and another one for its ethernet connection.
- It generally stays stable/permanent for a device.
- Currently modern systems uses a MAC address randomizer for privacy.
- Switch uses this addressing method to identify the sender and receiver of data in a LAN.

## Comaprison:
| MAC Address | IP Address |
|---|---|
|Works for local network communication at data link layer | Works at network layer |
| It consists of 6 bytes of hexadecimal character | It consists of 4 bytes(IPv4) or 16 bytes(IPv6) | 
| can be permanent for the interface | changes from each LAN connectivity(IP address in home network =/= IP address in school connection) |
| Used for local network communication | Used for communication between different networks |
## Worked Examples:
```
ip link
``` 

**Output:**
```
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP mode DEFAULT group default qlen 1000
    link/ether 00:15:5d:XX:XX:XX brd ff:ff:ff:ff:ff:ff
```
- `link/ether` refers to  the MAC address for the ethernet connection.
- Others can get multiple MAC address if the device is also connected to a network via Wi-Fi.

## Security Relevance:
- Exposed MAC address allows the networking device to be identfied / vulnerable for attacks more easily across networks.
- It becomes more easy to track if the device has old versions.

## Cybersecurity Relevance:
- In modern networks MAC address is not very useful for accurate identification (due to randomizer) rather combine it with other info such as IP address, logs, Data traffic, DHCP, Switch logs, etc.

### TOPIC RELATED TO STUDY LATER:
- ARP Spoofing
- MAC Flooding