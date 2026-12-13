# **OSI Model**

## Core Concept
- OSI stands for **Open Systems Interconnection**
- In networking between two devices, multiple processes occurs for different functions. For easier management of the similar networking functions, the OSI model groups them into responsibilities and organizes those responsibilities into 7-layers.
```
APPLICATION LAYER
(LAYER 7)

PRESENTATION LAYER
(LAYER 6)
                                        
SESSION LAYER
(LAYER 5)
                                        
TRANSPORT LAYER
(LAYER 4)
                                        
NETWORK LAYER
(LAYER 3)
                                        
DATA LINK LAYER
(LAYER 2)
                                        
PHYSICAL LAYER
(LAYER 1)                                        
```
- OSI Model is a primary/general structure to understand networking functions, which means it is not  necessary for everry modern device to follow the same framwork for functions.
- **It is imortant to note that any feature does not exclusively belong to any one particular layer**


## Physical Layer
- It deals with actual transmission of raw bits of data through physical or radio medium.
- e.g. Ethernet cables share raw bits as electrical signals from one device to another, Fiber optics uses light pulses and Wi-Fi uses radio waves.

## Data Link Layer
- It deals with communications inside a local network using frame and MAC addresses
- Layer 2 communicates in form of  frames(A form of data unit for Data Link Layer)
- e.g Switch (It examines the frames for destination MAC and forwarded the frame to the port allocated for the destination )

## Network Layer
- It deals with communication with other local networks via logical addressing and directing traffic to a nother network.
- e.g. Router (It analyzes the IP Packets for source IP and destination IP  and then forwards it towards destination IP)

## Transport Layer
- It deals with end-to-end data transportation
- Layer 4 involves ports and protocols mainly TCP and UDP
- e.g. TCP/UDP ports

## Session Layer
- It deals with establishing, maintaining and ending the communication between the applications
- In modern networking, these responsibilities may come under protocols/application 

## Presentation Layer
- It deals with reperesentation and transformation of data.
- Layer 6 involves functions such as data formatting, encoding, character representation, serialization, encryption and decryption.

## Application Layer
- It deals with interaction between user and application
- Layer 7 also has its own set of protocols known as **Application Layer Protocols**
- e.g. HTTP/HTTPS, DNS, SMTP, FTP

## Summary table
| Layer | Name | Data unit | Handles | Examples |
|---|---|---|---|---|
| 7 | Application | Data | User-facing network services | HTTP/HTTPS, DNS, SMTP, FTP |
| 6 | Presentation | Data | Formatting, encoding, encryption | TLS (loosely), character encoding |
| 5 | Session | Data | Starting, maintaining, ending sessions | Session management |
| 4 | Transport | Segment (TCP) / Datagram (UDP) | End-to-end delivery, ports | TCP, UDP |
| 3 | Network | Packet | Logical addressing, routing | IP, router |
| 2 | Data Link | Frame | Local delivery, MAC addresses | Switch, MAC |
| 1 | Physical | Bits | Raw bits over a medium | Cables, Wi-Fi radio, hub |

### Real Life Communication
```
Source Device --(DATA)-->   APPLICATION LAYER               APPLICATION LAYER  ---(DATA)---> Destination Device
                                (LAYER 7)                       (LAYER 7)
                                    ↓                               ↑
                            PRESENTATION LAYER              PRESENTATION LAYER
                                (LAYER 6)                       (LAYER 6)
                                    ↓                               ↑
                            SESSION LAYER                     SESSION LAYER 
                              (LAYER 5)                         (LAYER 5)
                                  ↓                                  ↑
                            TRANSPORT LAYER                   TRANSPORT LAYER
                                (LAYER 4)                        (LAYER 4)
                                    ↓                              ↑    
                            NETWORK LAYER                     NETWORK LAYER
                              (LAYER 3)                         (LAYER 3)
                                  ↓                                ↑
                            DATA LINK LAYER                 DATA LINK LAYER
                                (LAYER 2)                      (LAYER 2)
                                   ↓                                ↑            
                            PHYSICAL LAYER                    PHYSICAL LAYER 
                               (LAYER 1)    ---(BITS)--->       (LAYER 1)
                                
```
- - Interactive demo: [OSI website visualizer](https://xX_ethicallearner_Xx.github.io/cybersec-notes/01-networking/osi-website-visualizer.html)

## Cybersecurity Relevance
- In cybersecurity investigation or analysis it helps in concising the field of investigation for issue identification in which layer 
- Examples of attacks by layer:
  - Layer 2: MAC flooding, ARP spoofing
  - Layer 3: IP spoofing
  - Layer 4: SYN flood, port scanning
  - Layer 7: SQL injection, phishing, XSS

## Worked Examples
Commands I've already used, mapped to layers:

| Command | Shows | Layer |
|---|---|---|
| `ip link` | MAC address | 2 |
| `ip addr` | IP address | 3 |
| `ss -tn` | TCP connections and ports | 4 |
| `curl -I http://example.com` | HTTP response headers | 7 |

## Topics To Study Later On
- Encapsulation/Decapsulaiton

## Mistakes I Made
