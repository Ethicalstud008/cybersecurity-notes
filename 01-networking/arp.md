# ARP

## Core Concept
- ARP stands for **A**ddresss **R**esolution **P**rotocol
- It finds the **MAC address for a known IPv4 address** on the local network.
- Why it's needed: the IP says *who* to reach, but on a LAN frames are delivered using MAC addresses (see [mac-address](mac-address.md))
- Some other features of ARP are
 - ARP Proxy : Answering ARP request on behalf of another device
 - Reverse ARP(RARP) : Searching an IPv4 address for a known MAC address
 - Gratuitous ARP : Announcing its own IP-MAC mapping
- **IPv6** address uses NDP (Neighbour Discovery Protocol)

### ARP Process
1. **ARP request:** the device asks "Who has IP x.x.x.x?". It's sent as a **broadcast** (destination MAC `FF:FF:FF:FF:FF:FF`).
2. **Flooding:** the switch sends the broadcast out of all its ports. Devices that don't own that IP ignore it.
3. **ARP reply:** the owner replies directly (**unicast**) with its MAC address.
4. The sender saves the mapping in its ARP table, then sends the real data.

Let's visualize it in aN environment:
```
          Computer A --------{ARP Request}----------> Switch ----------> Computer B [IPv4: 123.21.146.03][MAC: BB:BB:BB:BB:BB:BB] ---------{ARP Reply}-----------> Computer A 
      [IPv4: 123.21.146.02]                                  ----------> Computer C [IPv4: 123.21.146.04][MAC: CC:CC:CC:CC:CC:CC]
[MAC Address: AA:AA:AA:AA:AA:AA]                             ----------> Computer D [IPv4: 123.21.146.06][MAC: DD:DD:DD:DD:DD:DD]
                                                             ----------> Computer E [IPv4: 123.21.146.08][MAC: EE:EE:EE:EE:EE:EE]
```
-  **Unicast** = one sender to one receiver. **Broadcast** = one sender to everyone on the local network.

### ARP Table
- It temporarily stores the IPv4-MAC address ARP data used recently.
- It behaves similar to DNS cache 
- Ipv6 addresses are also stored in a similar table called `neighbor table`

## Worked Example
```
ip neigh
```
**Output:**
```
172.26.16.1 dev eth0 lladdr 00:15:5d:XX:XX:XX STALE
```
```
ping -c 1 172.26.16.1
```
**Output:**
```
PING 172.26.16.1 (172.26.16.1) 56(84) bytes of data.

--- 172.26.16.1 ping statistics ---
1 packets transmitted, 0 received, 100% packet loss, time 0ms
```
```
ip neigh
```
**Output**
```
172.26.16.1 dev eth0 lladdr 00:15:5d:XX:XX:XX REACHABLE
```

- `lladdr` = the MAC address (link-layer address).
- `STALE` = the entry exists but hasn't been confirmed recently. `REACHABLE` = recently confirmed.
- The ping got no reply, yet the entry became `REACHABLE`. ARP and ping are separate: the device answered the ARP request, even though it didn't answer the ping.


## Security Relevance
- ARP has no built-in authentication which makes it vulnerable for attack.
- ARP Spoofing : a local network attack where an attacker sends fake Address Resolution Protocol (ARP) messages to link their own MAC address with a legitimate IP address, such as a router or another device.
- ARP Cache Poisoning : Filling the victim's ARP table with bogus IP-MAC mapping
- **Defenses:** Dynamic ARP Inspection on switches, static ARP entries for critical devices, encryption (HTTPS/VPN), and monitoring for ARP anomalies.