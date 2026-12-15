# DNS

## Core Concept
- **DNS** stands for Domain Name System
- It is a distributed system used for translation of domain names into their IP addresses and to provide information on other internet domains
- In simple words it is Internet's Phonebook which store IP addresses and their respective domain names
- It is present in the Application Layer of TCP/IP model ; it uses port 53 along with TCP or UDP 

## DNS Resolution 
- It is the process of translating domain name into its numeric IP address in order to connect the right server
- DNS lookup process works as:
1. Local DNS Cache Check
2. Recursive DNS Resolver
3. Root DNS Server
4. TLD DNS Server
5. Authoritative DNS Server
6. DNS Return and Cache

### DNS Records 
- It is the locally stored temporary data entries recorded while communicating a server via internet.
- It is stored to reduce the time of connecting to the recent server.
- It is only stored for a certain time known as `TTL`().
- Some common types are:
| Record Type | Purpose | Example |
|---|---|---|
| A | Maps a domain name to an IPv4 address |12.142.217.98|
| AAAA | Maps a domain name to an IPv6 address||
| MX |Maps a mail server responsible to recieve emails for a domain along with priority numbers|
| NS | Identifies the authoritative name server that manage DNS's domain zone |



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

```
dig AAA google.com
```
**Output**
```
; <<>> DiG 9.20.24-1ubuntu0.5-Ubuntu <<>> AAA google.com
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 48125
;; flags: qr rd ra; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1280
;; QUESTION SECTION:
;AAA.                           IN      A

;; AUTHORITY SECTION:
AAA.                    900     IN      SOA     ns1.dns.nic.AAA. admin.tldns.godaddy. 1797323821 1800 300 604800 1800

;; Query time: 195 msec
;; SERVER: 10.255.255.254#53(10.255.255.254) (UDP)
;; WHEN: Tue Dec 15 16:56:04 UTC 2026
;; MSG SIZE  rcvd: 99

;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 43140
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1280
;; QUESTION SECTION:
;google.com.                    IN      A

;; ANSWER SECTION:
google.com.             137     IN      A       142.251.43.46

;; Query time: 23 msec
;; SERVER: 10.255.255.254#53(10.255.255.254) (UDP)
;; WHEN: Tue Dec 15 16:56:04 UTC 2026
;; MSG SIZE  rcvd: 55
```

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

Link 2 (eth0)
    Current Scopes: none
         Protocols: -DefaultRoute -LLMNR -mDNS -DNSOverTLS DNSSEC=no/unsupported
     Default Route: no
```
