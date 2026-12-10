# Ports And Protocols

## Core Concept
- Ports are the numbered virtual endpoints of a traffic which specifies a unique number to each application or service on a device.
- Simply IP address identifies the network and device and Port identifies the network service on that device.
- Protocols are the rules used in the communication to define how a data is to be formatted, transmitted and received over a network.

## Ports
- Port is represented in the data traffic by "Port Number".
- Port number is a numerical identifier used by network communication to identify a particular endpoint or service associated with a host or device.
- It is generally used by TCP and UDP.
- It is represented along with IP address with the separator `:` [IP address:Port number ; 123.56.23.34:23] 
- It ranges from ` 0 - 65535` of size 16 bits.
- Common Examples:
|---|---|
| 22 |SSH (Secure shell) |
| 53 | DNS (Domain Name System) |
| 80 | HTTP (Hypertext Transfer Protocol) |
| 443 | HTTPS (Hypertext Transfer Protocol Secure) |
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
e.g HTTP define rules for "Web Communication", DNS define rules for "Domain Name Resolution" and SSH define rules for "Secure Remote Access". 

## Socket
- It is an endpoint used by an application for network communication.
- In simple words, it is combined package of IP address + Ports + Protocols which is used for sharing data.

## How Connection Actually works 
```
Client                                            Web server
192.168.1.10:51234  --->  Internet  --->  203.0.113.5:443
(source IP:port)                          (destination IP:port)
```
- The source Port is dynamically selected by device which allows a same device have multiple connections for multiple services to a network.

`Network flow / 5-Tuple`
1. Source IP
2. Source port
3. Destination IP
4. Destination port
5. Protocols(TCP/UDP)

## Worked Examples
Useful commands to try in Kali VM:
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
- `ss -tu` is a cmd used to show lists of TCP and UDP network ports.
- `-t`: Shows TCP sockets.
- `-u`: Shows UDP sockets.
- `-l`: Shows only listening sockets.
- `-p`: Shows the process name and PID using the socket.
- `-n`: Shows numeric addresses and port numbers instead of resolving host or service names.
**Reading the output:**
- `LISTEN` (TCP): waiting for incoming connections. `UNCONN` (UDP): UDP has no connection state.
- Port `53` = local DNS (`systemd-resolve`). Port `323` = time sync (`chronyd`).
- `127.0.0.x` = **loopback**, reachable only from this machine. `0.0.0.0` = reachable from the network.

## Cybersecurity Relevance
- Port number ≠ Guaranteed service identity
e.g. port 22 doesnt automatically mean SSH rather port 22 is commonly associated with ssh
- Port number is configurable by admin
- Attackers or malwares can run any port they want 
- In investigation/analysis port number is not a strong evidence/idea to identify the service requested by the host to a network 

## Topics to study later on
- Network Scanning 
- Service discovery
- OSI Model & TCPIP Model