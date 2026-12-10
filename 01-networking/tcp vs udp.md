# TCP v/s UDP

## Core Concept
- TCP and UDP are transport layer based proptocols.
- TCP and UDP both are useful for their different behaviour in modern world communications
- TCP communicates after establishing the proper connection.
- UDP directly sends to the server without any connection.

## Comparisons
|TCP|UDP|
|---|---|
|Transmission Control Protocol | User Datagram Protocol |
| Connection based transporation | Connectionless based transportatation |
| Data as byte stream | Data as independent message / Datagram |
| Reliable data delivery | No guaranteed delivery |
| High delay & less speed | Low delay & high speed |
| Ordered Based data transmission | No Order based data transmission |
| Multiple and complex protocol mechanisms | Simple and less protocol mechanism |
| Offers acknowledgement | No  acknowledgement |
| Data retransmission | No data retransmission |
| Slower with higher overhead | Faster with lower overhead |
| Does 3 way handshake | doesn't handshake |
| Control over data transmission | No control over data transmission |
| e.g. HTTP HTTPS FTP SMTP | e.g. DNS(Only for normal queries) DHCP VoIP Video/Voice calls |

**Note: DNS mostly uses UDP for normal queruies , but it switches to TCP for large responses or zone transfers**

## Basic Idea of 3-Way-Handshake
```
Client                    Server
  |------- SYN ------------>|    "I want to connect"
  |<------ SYN-ACK ---------|    "OK, I'm ready too"
  |------- ACK ------------>|    "Connection established"
```
- The handshake **sets up the connection** and synchronizes sequence numbers.
- Reliability comes afterwards: the receiver ACKs data it got, and the sender retransmits whatever is missing.
- Closing a connection uses `FIN` (or `RST` to abort immediately).
## Worked Examples
Terminal 1 opens a real TCP connection:
```bash
nc example.com 80
```

Terminal 2:
```bash
ss -tn
ss -uan
```

**Output:**
```
State                      Recv-Q                      Send-Q                                            Local Address:Port                                               Peer Address:Port
ESTAB                      0                           0                                                 172.26.XXX.XXX:45234                                             104.20.XX.XXX:80
```
```
State                       Recv-Q                      Send-Q                                             Local Address:Port                                             Peer Address:Port
UNCONN                      0                           0                                                     127.0.0.54:53                                                    0.0.0.0:*
UNCONN                      0                           0                                                  127.0.0.53%lo:53                                                    0.0.0.0:*
UNCONN                      0                           0                                                 10.255.255.XXX:53                                                    0.0.0.0:*
UNCONN                      0                           0                                                      127.0.0.XXX:323                                                   0.0.0.0:*
UNCONN                      0                           0                                                      127.0.0.XXX:323                                                   0.0.0.0:*
UNCONN                      0                           0                                                          [::XXX]:323                                                      [::]:*
UNCONN                      0                           0                                                          [::XXX]:323                                                      [::]:*
```
- TCP shows `ESTAB` (established), which means the handshake is done.
- UDP has no connection state, so sockets show as `UNCONN`

## Cybersecurity Relevance
- Network scanning behaves differently for them: TCP scans can use the handshake responses, while UDP scans are slower and less certain because there's no reply by design.
- TCP flags (`SYN`, `SYN-ACK`, `ACK`, `FIN`, `RST`) are what analysts read in traffic and what scanners use.[`FIN`: graceful close, "I'm done sending". Both sides agree to end. `RST`: abrupt close, "abort now". Often means nothing is listening on that port, or an error.]
- Attacker can use `DoS attck / SYN flood` for TCP based commuinications
- Attacker uses `DDoS attack / UDP amplification` for UDP based communications
- Firewalls usually write separate rules for TCP and UDP.

### SYN-Flood
- Sends SYN to server thousands of time per second
- Server sends SYN-ACK and waits for ACK 
- Server waiting list piles up leading to server overload and crash

### UDP Amplification
- Attacker sends a tiny request to public server in the Victim's name(Victim's IP as address)
- Server sends a big reply or data packet to the victim
- Multiple request leads to victim getting flooded

## Topics to study later on
- Wire shark
- Network scanning
- DoS vs DDoS