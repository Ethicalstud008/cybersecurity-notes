# Ports And Protocols

## Core Concept
- Ports are the numbered virtual endpoints of a traffic which specifies a unique number to each application or service on a device.
- Simply IP address identifies the network and device and Port identifies the network service on that device.
- Protocols are the rules used in the communication to define how a data is to be formatted, transmitted and received over a network.

## Ports
- Port is represented in the data traffic by "Port Number".
- Port number is a numerical identifier used by network communication to identify a particular endpoint or service associated with a host or device.
- It is generally used by TCP and UDP.
- It is represented along with IP address with the prefix `:` [IP address:Port number ; 123.56.23.09:23] 
- It ranges from ` 0 - 65535` of size 16 bits.
- Common Examples:
`22` --> SSH (Secure shell)
`53` --> DNS (Domain Name System)
`80` --> HTTP (Hypertext Transfer Protocol)
`443` --> HTTPS (Hypertext Transfer Protocol Secure)
- **It is important to note that port assignment also has its own exceptions and details which means it does not guarantee the application or service**
- e.g. HTTPS uses 443 as port number generally but seeing port number 443 does not necessarily mean HTTPS 
- Some common port number ranges:

| Port | Range | Used for |
|---|---|---|
|Well-known | 0-1023 | Widely used for network services|
|Registered| 1024 - 49151 | Associated with applications and services registered officially for use |
| Dynamic/Private | 49152 - 65535 | Used dynamically for temporary client-side connections |

## Protocols
- It is a set of rules used by a device for communication.
- It is used at different levels of Network Stack 
e.g HTTP deine rules for "Web Communication", DNS define rules for "Domain Name Resolution", SSH define rules for "Secure Remote Access" and ICMP defines for "Network Control/Diagnostics"

## Socket
- It is an endpoint used by an application for network communication.
- In simple words, it is combined package of IP address + Ports + Protocols which is used for sharing data.

## How Connection Actually works 
**Client** ----[193.176.43.09(Source IP):51234(Source Port)]---> **Internet**----[230.176.07.205(Destination IP):443(Destination Port)]-->**Web Server**
- The source Port is dynamically selected by device which allows a same device have multiple connections for multiple services to a network.

`Network flow` 
1. Source IP
2. Source port
3. Destination IP
4. Destination port
5. Protocols(TCP/UDP)

## Worked Examples
Useful commands to try in Kali VM:
```
ss -tuln
```
`Output:`
```
Netid        State         Recv-Q        Send-Q                Local Address:Port               Peer Address:Port
udp          UNCONN        0             0                          127.0.0.XX:53                      0.0.0.0:*
udp          UNCONN        0             0                       127.0.0.XX%lo:53                      0.0.0.0:*
udp          UNCONN        0             0                      10.255.255.XXX:53                      0.0.0.0:*
udp          UNCONN        0             0                         127.0.0.XXX:323                     0.0.0.0:*
udp          UNCONN        0             0                         127.0.0.XXX:323                     0.0.0.0:*
udp          UNCONN        0             0                             [::XXX]:323                        [::]:*
udp          UNCONN        0             0                             [::XXX]:323                        [::]:*
tcp          LISTEN        0             4096                   127.0.0.XXX%lo:53                      0.0.0.0:*
tcp          LISTEN        0             4096                      127.0.0.XXX:53                      0.0.0.0:*
tcp          LISTEN        0             1000                   10.255.255.XXX:53                      0.0.0.0:*
```
Or you can use
```
ss -tulpn
```
`Output:`
```
Netid  State   Recv-Q  Send-Q      Local Address:Port     Peer Address:Port  Process
udp    UNCONN  0       0               127.0.0.XXX:53            0.0.0.0:*      users:(("systemd-resolve",pid=82,fd=18))
udp    UNCONN  0       0            127.0.0.XXX%lo:53            0.0.0.0:*      users:(("systemd-resolve",pid=82,fd=16))
udp    UNCONN  0       0            10.255.255.XXX:53            0.0.0.0:*
udp    UNCONN  0       0               127.0.0.XXX:323           0.0.0.0:*      users:(("chronyd",pid=236,fd=4))
udp    UNCONN  0       0               127.0.0.XXX:323           0.0.0.0:*
udp    UNCONN  0       0                   [::XXX]:323              [::]:*
udp    UNCONN  0       0                   [::XXX]:323              [::]:*      users:(("chronyd",pid=236,fd=5))
tcp    LISTEN  0       4096         127.0.0.XXX%lo:53            0.0.0.0:*      users:(("systemd-resolve",pid=82,fd=17))
tcp    LISTEN  0       4096            127.0.0.XXX:53            0.0.0.0:*      users:(("systemd-resolve",pid=82,fd=19))
tcp    LISTEN  0       1000         10.255.255.XXX:53            0.0.0.0:*
```

## Cybersecurity Relevance
- Port number =/= Guaranteeed service identity
e.g port 22 doesnt automatically mean SSH rather port 22 is commonly associated with ssh
- Port number is configurable by admin
- If admin access is breached then the user connecting to the network can also face a data breach with false service port
- In investigation/analysis port number is not a strong evidence/idea to identify the service requested by the host to a network 

## Topics to study later on
- Network Scanning 
- Service discovery
- OSI Model & TCPIP Model