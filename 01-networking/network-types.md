# Network Types

## Core Concept:
They are distinguished on the basis of the scale/scope of a network.
1.PAN
2.LAN
3.MAN
4.WAN

## Comparison
|Types |        Full-Form            |         Range           |                     Owner                       |
| --- | --- | --- | --- |
|PAN   | Personal Area Network       | Small(10mts)            | User                                            |
|LAN   | Local Area Network          | Large(10mts-1~2km)      | Private individual/organizations                |
|MAN   | Metropolitan Area Network   | Larger(5km-50km)        | Large organizations, City/Local govt. body, ISP |
|WAN   | Wide Area Network           | Largest(50km to 100+km) | Telecom carriers, ISP or Large enterprises      |

### PAN [PERSONAL AREA NETWORK]:
It deals with personal devices around an individual user such as Smartphone is connected to Wireless-earphone(Bluetooth), Smartwatch(Bluetooth), Tablet(Hotspot/Bluetooth), Wireless keyboard(Bluetooth), etc.
These connected devices share sensitive or personal information within the network by communicating through host.
It also covers device connected via wired connections such as USB/Thunderbolt connections instead of wireless connections which is more prone to vulnerabilites.
Wired PAN prevents attacks from nearby wireless links via malware injection/eavesdropping/forced-unauthorized pairing.

### LAN [LOCAL AREA NETWORK]:
It deals with devices connected within certain physical area such as router/switch connected to laptop, smart tv, printer, home server, smartphone, tablet, computer/pc, etc.
These devices are interconnected (Data from one device --> Data to any other connected device), which means it does not involve pathway to go through the host.
It is best used for local environments such as organizations, offices, schools, homes, etc.

### MAN[METROPOLITAN AREA NETWORKS]:
It is a compilation/connections of several LAN within the area to a single network(MAN) 
It covers a larger geographic area such as city or metropolitan region  which means highly complex network connections 

### WAN [WIDE AREA NETWORKS]:
It deals with connecting networks across larger geographic area which means connecting different cities, different states , different countries or even continents i.e. INTERNET.
It can be both interconnected(connected with networks across continents/countries) or private network(only connected to a WAN , it communicates with others via WAN ) 
It is the most complex networking level  (WAN ----> several MAN ------> several LAN )

## Examples:
Useful command in Kali Linux VM--
```bash
ip a
ip r
```
## Cybersecurity POV / Relevance:
-PAN : risky if any of the connected devices has any vulnerability. Wireless PAN can be attacked by anyone nearby the range if devices aren`t well protected.
-LAN  : devices communicate with each other directly instead of via host, so one compromised device can reach others.
-Larger networks [MAN/WAN] have more users and more entry points , which means a bigger attack surface
