# **TCP/IP Model**

## Core Concept
- TCP/IP Model is a practical networking model on which internet actually runs.
- It only involves 4 layer of responsibilities/functions.
  1. Network Access Layer
  2. Internet Layer
  3. Transport Layer
  4. Application Layer

### Application Layer
- This Layer deals with application-level protocols such as HTTP/HTTPS, DNS, SSH, SMTP, etc.
- It also deals with services which allow the applications to communicate over the internet.

### Transport Layer
- It deals with end-to-end communication using ports and protocols such as TCP/UDP

### Internet Layer
- It deals communication between different LAN using IP addresses
- It handles logical addressing and IP routing to forward packets across multiple network

### Network Access Layer
- It deals with communication across a LAN using MAC addresses, Ethernet, Wi-Fi, frames and other physical transmission

## OSI vs TCP/IP
| TCP/IP | OSI layers it covers |
|---|---|
| Application | 7 Application, 6 Presentation, 5 Session |
| Transport | 4 Transport |
| Internet | 3 Network |
| Network Access | 2 Data Link, 1 Physical |


## Workflow Of TCP/IP Model
```
Source Computer ---(SENDS REQUEST FOR A WEBSITE)---> Application Layer                                                                          Application Layer ---(RECEIVES THE REQUEST FOR THE WEBSITE)-> Web server
                                                            ↓                                                                                             ↑
                                                      Transport Layer                                                                             Transport Layer
                                                            ↓                                                                                             ↑
                                                        Internet Layer                                                                              Internet Layer
                                                            ↓                                                                                             ↑      
                                                    Network Access Layer ---(SENDS  FRAMES/DATA INTO ROUTER)---> Router -----> Internet ----> Network Access Layer
```

### **Encapsulation**
- In this process each layer add its own layer-specific information (called as header/trailer) as it travels down from top layer to bottom layer of OSI or TCP/IP model of the source device.
```
Application      [ HTTP data ]
Transport        [TCP hdr][ HTTP data ]                                 = segment
Internet         [IP hdr][TCP hdr][ HTTP data ]                         = packet
Network Access   [Eth hdr][IP hdr][TCP hdr][ HTTP data ][Eth trailer]   = frame, sent as bits
```

### **Decapsulation** 
- In this process each layer removes its own layer-specific information as it travels up from bottom layer to top layer of the OSI or TCP/IP model of destination device.

## Worked Examples
Terminal 1:
```bash
sudo tcpdump -n -e -c 10 -i eth0 'tcp port 80'
```
Terminal 2 (after tcpdump started):
```bash
curl http://example.com
```
**Machine Output**
```
[sudo: authenticate] Password:
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on eth0, link-type EN10MB (Ethernet), snapshot length 262144 bytes
11:56:05.198410 00:15:5d:XX:XX:XX > 00:15:5d:XX:XX:XX, ethertype IPv4 (0x0800), length 74: 172.26.XX.XXX.42718 > 172.66.147.243.80: Flags [S], seq 4205413796, win 64240, options [mss 1460,sackOK,TS val 1900161148 ecr 0,nop,wscale 9], length 0
11:56:05.232103 00:15:5d:XX:XX:XX > 00:15:5d:53:d4:1d, ethertype IPv4 (0x0800), length 74: 172.66.XXX.XXX.42718 > 172.26.XX.XXX.42718: Flags [S.], seq 2466686279, ack 4205413797, win 65535, options [mss 1276,sackOK,TS val 1451413197 ecr 1900161148,nop,wscale 13], length 0
11:56:05.232553 00:15:5d:XX:XX:XX > 00:15:5d:XX:XX:XX, ethertype IPv4 (0x0800), length 66: 172.26.XX.XXX.42718 > 172.66.147.243.80: Flags [.], ack 1, win 126, options [nop,nop,TS val 1900161182 ecr 1451413197], length 
11:56:05.233094 00:15:5d:XX:XX:XX > 00:15:5d:XX:XX:XX, ethertype IPv4 (0x0800), length 141: 172.26.XX.XXX.42718 > 172.66.147.243.80: Flags [P.], seq 1:76, ack 1, win 126, options [nop,nop,TS val 1900161183 ecr 1451413197], length 75: HTTP: GET / HTTP/1.1
11:56:05.270343 00:15:5d:XX:XX:XX > 00:15:5d:53:d4:1d, ethertype IPv4 (0x0800), length 66: 172.66.147.243.80 > 172.26.XX.XXX.42718: Flags [.], ack 76, win 16, options [nop,nop,TS val 1451413237 ecr 1900161183], length 0
5 packets captured
10 packets received by filter
0 packets dropped by kernel
```
**Output (masked and trimmed):**
```
MAC-me > MAC-router  172.26.XX.XXX.42718 > 172.66.147.243.80: Flags [S],  seq 4205413796
MAC-router > MAC-me  172.66.147.243.80 > 172.26.XX.XXX.42718: Flags [S.], seq 2466686279, ack 4205413797
MAC-me > MAC-router  172.26.XX.XXX.42718 > 172.66.147.243.80: Flags [.],  ack 1
MAC-me > MAC-router  172.26.XX.XXX.42718 > 172.66.147.243.80: Flags [P.], seq 1:76, ack 1: HTTP: GET / HTTP/1.1
MAC-router > MAC-me  172.66.147.243.80 > 172.26.XX.XXX.42718: Flags [.],  ack 76
```

- Packets 1-3 are the **TCP 3-way handshake**: SYN, SYN-ACK, ACK.
- Packet 4 is the HTTP request (Application layer). Packet 5 is the server acknowledging 75 bytes.
- **Each layer is visible:** MACs (Network Access), IPs (Internet), ports and flags (Transport), HTTP (Application).
- The MACs are my VM and my router, not the web server, because a MAC only covers the next hop.

## Cybersecurity Relevance
- TCP/IP model helps in identifying the place of issue or which layer has it , it helps in identifying the right tool as per the  layer.
- Tools like Wireshark and tcpdump show each layer's headers in a captured packet.
- Firewalls make decisions by reading headers, such as IP addresses and ports.
- Encapsulation is also how tunnels and VPNs work: a packet gets wrapped inside another packet.

## To Study Later On
- Wireshark
- VPN and Tunneling

## Mistakes I made
- Ran tcpdump, stopped it, and only then ran curl, so nothing was captured. It must be running while the traffic happens.