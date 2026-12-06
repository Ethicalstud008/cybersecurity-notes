# Network Devices

## Core Concept:
Network devices mainly used to manage or direct traffic in a network.Example of such devices are:

1. Router: It connects the devices to internet/global network.
```
Source LAN ----> Internet/Other Destination LAN
```

2. Switch: It connects devices and other network devices in a LAN.
           It communicates with devices via their MAC addresses as a token of identification,it learns the MAC addresses of its connected devices on which port then it examines the data received from one and forwards it to only the destination port.
           It can also act as HUB if destination is not provided
```
Source Device --SWITCH--> Destination Device
```
3. Hub: It receives traffic from one connected device and directs/floods it into every connnected devices/ports.
        It receives data and broadcasts it to all its connected devices irrespective of its need by other devices.
```
 Source Device --HUB--> All connected devices
```

4. Access Point: It connects devices with the network via wireless access
                Its best example is Wireless router  (Physical device combining a router,a switch and a access point) which is used to connect smartphones, tablets, smart tv, etc. to the internet via wireless connection.
                The device communicates wirelessly with the accesss point , the traffic is then directed into the switch which is then forwarded towards router.
```
Source Device --ACCESSPOINT--> Local LAN/ Internet
```

## Comparison:
|Device|Works with|Sends traffic to|
|---|---|---|
|Router       | IP addresses     | Another Network      |
|Switch       | MAC addresses    | Destination Device   |
|Hub          | Nothing          | Every Port           |
|Access Point | Wireless Signals | Wired Network/Switch |

## Worked Example:
Commands in KALI VM:
```bash
ip route | grep default  #my default gateway = my router`s IP
ip neigh                 #devices my machine knows on the LAN
```

## Security relevance
-**Hub**: The traffic can be seen by every connected devices which is a concern for data privacy.
-**Switch**: Harder to sniff attacks but still attackable via ARP spoofing / MAC flooding.
-**Router**: If device is not formatted/secured then it can be attacked due to default passwords/open ports/outdated firmware. 
-**Access Point**: Weak Wi-Fi security or a fake "evil twin" AP can expose the connected users.