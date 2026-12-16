# DNS

## Core Concept
- **DNS** stands for Domain Name System
- It is a distributed system used for translation of domain names into their IP addresses and to provide information on other internet domains
- In simple words it is Internet's Phonebook which store IP addresses and their respective domain names
- It is present in the Application Layer of TCP/IP model ; it uses port 53 along with TCP or UDP 

## DNS Resolution 
- It is the process of translating domain name into its numeric IP address in order to connect the right server
- DNS lookup process works as:
1. **Local cache check:** the browser/OS checks if it already knows the answer.
2. **Recursive resolver:** if not, the device asks a recursive resolver (from the ISP, router, or something like 8.8.8.8). The resolver checks its own cache too.
3. **Root server:** the resolver asks "who handles `.com`?" The root doesn't know the IP, it **refers** the resolver to the `.com` TLD servers.
4. **TLD server:** asked "who handles `google.com`?", it refers the resolver to the domain's **authoritative** servers.
5. **Authoritative server:** holds the real records and returns the IP address and TTL.
6. **Return and cache:** the resolver caches the answer for the TTL and returns it to the device, which caches it too.

```
Device --> Resolver --> Root          "ask the .com servers"
                   --> TLD (.com)     "ask google.com's name servers"
                   --> Authoritative  "google.com = 142.251.xxx.xxx, TTL 300"
Device <-- Resolver (answer, cached for the TTL)
```

### DNS Records 
- Records are the entries stored in the **Authoritative DNS Server** for a domain name
- Some common types are:

| Record Type | Purpose | Example |
|---|---|---|
| A | Maps a domain name to an IPv4 address | 12.142.217.98 |
| AAAA | Maps a domain name to an IPv6 address| 2001:db5::1 |
| MX |Maps a mail server responsible to receive emails for a domain along with priority numbers| mail.example.com |
| NS | Identifies the authoritative name server that manage DNS's domain zone | ns1.example.com |


### DNS Caching
- It is the locally stored temporary data entries recorded while communicating a server via internet.
- The device stores the recent DNS-to-IP address temporarily in its memory.
- It reduces the network traffic and loads the page faster.
- It is only stored for a certain time known as `TTL`(**'Time To Live'** is the value to set the time limit of the DNS cache before new DNS lookup is needed).

- Example:
**First Time Request**
`Source`---> `DNS Recursive Resolver` <--[DNS cache ]--> `Root Server` ---> `TLD Server` ----> `Authoritative DNS Server` ---> `IP Address`
**Second Time Request**
`Source` ---> `DNS Recursive Resolver` ---> `IP Address`

## Worked Examples
```
dig google.com
```
**Output**
```
; <<>> DiG 9.20.24-1ubuntu0.5-Ubuntu <<>> google.com
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 2852
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1280
;; QUESTION SECTION:
;google.com.                    IN      A

;; ANSWER SECTION:
google.com.             85      IN      A       142.251.222.142

;; Query time: 87 msec
;; SERVER: 10.255.255.254#53(10.255.255.254) (UDP)
;; WHEN: Tue Dec 15 16:54:22 UTC 2026
;; MSG SIZE  rcvd: 55
```
**Output2**
```
; <<>> DiG 9.20.24-1ubuntu0.5-Ubuntu <<>> google.com
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 5992
;; flags: qr rd ra ad; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 0

;; QUESTION SECTION:
;google.com.                    IN      A

;; ANSWER SECTION:
google.com.             70      IN      A       142.251.222.142

;; Query time: 11 msec
;; SERVER: 10.255.255.254#53(10.255.255.254) (UDP)
;; WHEN: Tue Dec 15 16:54:37 UTC 2026
;; MSG SIZE  rcvd: 44
```
- In `Answer Section` the number `70` `85` is the TTL value

```
dig AAAA google.com
```
**Output**
```
; <<>> DiG 9.20.24-1ubuntu0.5-Ubuntu <<>> AAAA google.com
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 51741
;; flags: qr rd ra; QUERY: 1, ANSWER:z 4, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1280
;; QUESTION SECTION:
;google.com.                    IN      AAAA

;; ANSWER SECTION:
google.com.             238     IN      AAAA    2404:6800:4000:100e::66
google.com.             238     IN      AAAA    2404:6800:4000:100e::64
google.com.             238     IN      AAAA    2404:6800:4000:100e::8b
google.com.             238     IN      AAAA    2404:6800:4000:100e::71

;; Query time: 115 msec
;; SERVER: 10.255.255.254#53(10.255.255.254) (UDP)
;; WHEN: Wed Dec 16 14:48:07 UTC 2026
;; MSG SIZE  rcvd: 151
```
- This command shows the DNS info for IPv6 address of google.com

```
resolvectl status
```
**Output**
```
Global
         Protocols: -LLMNR -mDNS -DNSOverTLS DNSSEC=no/unsupported
  resolv.conf mode: foreign
Current DNS Server: 10.255.255.254
       DNS Servers: 10.255.255.254

```

## Cybersecurity Relevance
- DNS log shows us which domain name is looked up in the server
- **DNS Monitoring** is used for network monitoring, threat detection, Incident investigation, Malware analysis, Traffic analysis
- **DNS monitoring:** DNS logs show which domains devices look up. This helps detect malware contacting its server, phishing and lookalike domains, and supports incident investigation and traffic analysis. It shows domain names, not the content of the traffic.
- **DNS spoofing / cache poisoning:** a fake answer ends up in a resolver's cache, sending users to the wrong IP.
- **DNS tunneling:** data hidden inside DNS queries to sneak it out of a network.
- Classic DNS is **not encrypted**, so anyone on the path can see which domains are looked up. DoH/DoT encrypt it, and DNSSEC verifies that answers are authentic.
- Attackers enumerate DNS records for reconnaissance. Only do this on targets you have permission for.