# Subnet Mask And CIDR Notation

## Core Concept
- An IPv4 address has two parts: a **network portion** (which network) and a **host portion** (which device on it).
- Subnet mask is used in IP address to define the boudary between the network and the host portion of an IPv4 address.
- In the mask, `1` = network bit and `0` = host bit.
  - `255.255.255.0` = `11111111.11111111.11111111.00000000`, so 24 network bits and 8 host bits.
- **Network address = IP AND mask** (bitwise AND):
  - `192.168.1.10` AND `255.255.255.0` = `192.168.1.0`- It helps in distinguishing the network and host bits 
- It is mainly used in an organization for easier management / segmentation of large number of networks.
- For easier representation **CIDR** notations which is separated from IP address by '/'
- It ranges from `0.0.0.0 - 255.255.255.0` with default options as `/8`,`/16`,`/24`

## Segmentation example
- Segmentation only works when firewall rules enforce it. The subnet mask doesn't block anything by itself
A company splits its network into subnets:
- `10.0.1.0/24`: employees
- `10.0.2.0/24`: CCTV
- `10.0.3.0/24`: data servers
- If firewall applied rules then employees can't access the CCTV / Data severs without exceptions or permission from admin/firewall.


 `Again` The subnets keep groups separate. **Firewall/router rules** then decide which subnet can talk to which. The mask alone blocks nothing.

## Common prefixes
| CIDR | Mask | Total addresses | Usable hosts | Typical use |
|---|---|---|---|---|
| /8 | 255.0.0.0 | 16,777,216 | 16,777,214 | Large enterprise / ISP |
| /16 | 255.255.0.0 | 65,536 | 65,534 | Medium business, campus |
| /20 | 255.255.240.0 | 4,096 | 4,094 | My Kali VM's network |
| /24 | 255.255.255.0 | 256 | 254 | Home / small office |
| /30 | 255.255.255.252 | 4 | 2 | Point-to-point links |
| /32 | 255.255.255.255 | 1 | 1 | A single host |

Usable hosts = 2^(32 - prefix) - 2 (minus the network address and the broadcast address). /32 is a special case: one host.

## CIDR Notation
- CIDR stands for **C**lassless **I**nter **D**omain **R**outing , it uses a prefix to represent the subnet mask used for the IP
`192.168.1.10/24` is the same as `192.168.1.10` with mask `255.255.255.0`.
- It uses `/` as prefix , it ranges from `/0 - /32` for IPv4 and `/0 - /128` for IPv6 
- IPv6 doesn't used dotted masks at all, only the prefix. `/64` is the standard LAN size.
- CIDR replaced the old fixed classes (A = /8, B = /16, C = /24) with flexible sizes. 

## Working Idea
Home LAN `192.168.1.0/24`: laptop `192.168.1.10`, printer `192.168.1.20`, router `192.168.1.1`.
1. **Laptop to printer:** destination `192.168.1.20` AND mask = `192.168.1.0`, the same as my own network. Same subnet, so the data goes directly through the switch.
2. **Laptop to a website (e.g. `8.8.8.8`):** `8.8.8.8` AND mask = `8.8.8.0`, which is different from mine. Different subnet, so the laptop sends it to the default gateway `192.168.1.1` and the router forwards it toward the internet.

## Worked Examples
```
ip addr
```
`Output`
```
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet 10.255.255.254/32 brd 10.255.255.254 scope global lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host proto kernel_lo
       valid_lft forever preferred_lft forever
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    link/ether 00:15:5d:XX:XX:XX brd ff:ff:ff:ff:ff:ff
    inet 172.26.XXX.XXX/20 brd 172.26.31.255 scope global eth0
       valid_lft forever preferred_lft forever
    inet6 fe80::215:5dff:XXXX:XXX/64 scope link proto kernel_ll
       valid_lft forever preferred_lft forever
```
```
ip -4 addr
```
`Output`
```
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet 10.255.255.254/32 brd 10.255.255.254 scope global lo
       valid_lft forever preferred_lft forever
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    inet 172.26.XXX.XXX/20 brd 172.26.31.255 scope global eth0
       valid_lft forever preferred_lft forever
```
- `ip -4 addr` only shows the IPv4 address only for IPv6 use:
 ```
  ip -6 addr
```

- `/20` represents the network boundary in my device IP which means my network uses `Subnet mask`
- My VM IPv4 has 20 bit for network portion with subnet mask as `255.255.240.000`
- `/64`is the CIDR notation which represents the network boundary directly in IP address as it doesnt uses `Subnet mask`
- My VM IPv6 has 64 bit for network portion which is default IPv6 subnet

```
ip route
```
`Output`
```
default via 172.26.XXX.XXX dev eth0 proto kernel onlink
172.26.XXX.0/20 dev eth0 proto kernel scope link src 172.26.XXX.XXX
```
- `default via ...` is the **default gateway** (the router). Traffic for other networks goes here.
- `172.26.XXX.0/20` is my local network. Traffic inside it doesn't need the router.
- `src 172.26.XXX.XXX` is my VM's own IP.

## Cybersecurity Relevance
- Subnets enable **network segmentation** which limits lateral movement.
- Scanning tools take CIDR ranges (e.g. `192.168.1.0/24` means 254 hosts). Knowing the prefix tells you how big a scan target is, and **scans must stay inside the permitted scope**.

## To study later on
- Subnet Calculation (splitting a /24 subnet into smaller subnets)
- routings
- VLANS / Firewall
- Network Segmentation / Network Scanning / Incident Investigation
