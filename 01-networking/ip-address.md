# IP Address

## Core Concept
- IP address stands for Internet Protocol Address which is a unique number assigned to a device on a network to be used for communication.
- In simple word for computers or other networking devices it is a digital version of email address used for identifying the device and route the traffic to the device.
Currently there are types of commonly used IP Addresses which are:
1. IPV4
2. IPV6 

## IPV4
- e.g. `198.207.8.20`
- IPV4 = **I**nternet **P**rotocol **V**ersion **4**
- It uses 32 bits for representation 
- It consist of four octet separated by dots(`.`) each octet can range (0 - 255) {`Octet = 8 bits`}
- It gives us about 4.3 billion unique IP addresses.
- Still it fell short which lead to introduction of IPV6.

## IPV6
- e.g. `2001:db8:1542:0000:08af:6798:4a2e:0203`
- Shortened: `2001:db8:1542::8af:6798:4a2e:203`
- IPV6 = **I**nternet **P**rotocol **V**ersion **6**
- It uses 128 bits for representation.
- It consist of 8 groups of hexadecimal characters separated by colon(`:`) 
- It gives us an enormous number of IP addresses
- In some addresses `::` is used to shorten the run of zeros which can only be used once per address.

## Rough Working Idea
Let's think we have laptop connected to the router which is connected to internet. When we open a website the device sends a data traffic with the source IP(User's Device IP) and Destination IP(Web server IP) to ther router. Then the router processes and analyze the traffic via `IP Addressing`[In which devices and networks are logically located] forwards the traffic to its destination server by `Routing`[Moves traffic to the destination IP].
My laptop is connected to the router, which is connected to the internet. When I open a website:
1. DNS turns the website name into the web server IP
2. My device sends traffic with a source IP(My device IP) and destination IP(Web server IP) to the router
3. Router reads the traffic and identify its destination IP and directs the traffic to the web server which is known as `IP routing`.

## Private vs. Public IP
- **Private**: used inside a LAN, not reachable directly from the internet. Ranges: `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`.
- **Public**: used on the internet, assigned by the ISP.
- The router uses **NAT** to let many private devices share one public IP.

 ## Worked Examples
Commands useful for KALI VM in this topic:
```
ip addr
```
`Output:`
```
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    link/ether 00:15:5d:XX:XX:XX brd ff:ff:ff:ff:ff:ff
    inet 172.26.XX.XXX/20 brd 172.26.31.255 scope global eth0
       valid_lft forever preferred_lft forever
    inet6 fe80::215:5dff:XXXX:XXX/64 scope link proto kernel_ll
       valid_lft forever preferred_lft forever
```
- `inet` refers to IPV4 which is **172.26.XX.XXX/20** the number written after "/" is a CIDR number.
- IPV6 referred as `inet6` which is **fe80::215:5dff:XXXX:XXX/64** and the number written after "/" is its CIDR number. Also `fe80::` means it only works for local network

## Cybersecurity Relevance
- IP address can only tell about the source of the traffic and its destination only.
- Though it is useful enough to investigate and track traffic in a network.
- IP address cant tell us about the user , it can only tell about the location of the traffic.
- IP Address though can be hidden by using VPN / NAT / proxy servers which changes the source IP.

## Concepts to study later on
- CIDR Number
- NAT / VPN / Proxy