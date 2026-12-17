# DHCP

## Core Concept
- DHCP stands for Dynamic Host Configuration Protocol
- It automatically provides the network configurations such as IP address, subnet mask, gateaway and DNS server
- It also assigns the DNS server for a network

| Manual Configuration || DHCP 
|---|---|
| Each device needs to be configured manually || Automatically provides configuration to the device 
| Consumes more time | Takes less time |
| High chances of error | Less chances of error |
| IP address can cause conflicts | Prevents IP address conflicts |
| Difficult to manage | Easier Management for large networks |

## Workflow
It follows a 4 step communication process
```
Device                           DHCP server (router)
  |------ Discover (broadcast) ------>|
  |<----- Offer: 192.168.1.10 --------|
  |------ Request: I'll take it ----->|
  |<----- Acknowledge: lease 24h -----|
```
In short **DORA**
|Step| Message |Meaning|
|D|	Discover| Your device shouts to everyone: "Is there a DHCP server? I need an address."|
|O|	Offer| The server replies: "You can use 192.168.1.10."|
|R|	Request| Your device: "Yes please, I'll take that one."|
|A|	Acknowledge| The server: "Confirmed, it's yours for the next 24 hours."|

### DHCP Lease
- DHCP provides an IP address and other network configuration only for a certain time period (also known as DHCP lease )
- Lease Renewal : DHCP server renews the time interval if the device remains connected even after time limit
- Lease Expire : DHCP server makes the network configuration available for use 

## Worked Examples

```
ip addr
```
**Output:**
```
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    link/ether 00:15:5d:1d:3e:ea brd ff:ff:ff:ff:ff:ff
    altname enx00155d1d3eea
    inet 172.26.27.142/20 brd 172.26.31.255 scope global eth0
       valid_lft forever preferred_lft forever
    inet6 fe80::215:5dff:fe1d:3eea/64 scope link proto kernel_ll
       valid_lft forever preferred_lft forever
```
- `valid_lft forever` means this network configuration is assigned without any timelimit 
- It is generally found incase of VMs and WSLs

## Security Relevances
- Attackers can use `Rogue DHCP server(fake gateway/ DNS)` and `DHCP starvation` to pentest the network.
- The network is vulnerable if the DHCP server doesnt have safety features such as `DHCP snooping`.
