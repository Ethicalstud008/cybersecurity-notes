# TLS/SSL  

## Core Concept
- It provides a secure way for communication between client and web servers.
- **TLS** stands for **T**ransport **L**ayer **S**ecurity and **SSL** stands for **S**ecure **S**ockets **L**ayer.
-  SSL is the old version and is **deprecated and insecure**. TLS replaced it, and TLS 1.2 and 1.3 are what's used today.
- It solves the three important problem of communication
  1. **Confidentiality**: data is encrypted.
  2. **Integrity**: any tampering with the data is detected.
  3. **Authentication**: the server proves its identity with a certificate signed by a trusted CA.

### Where it fits
```
1. TCP handshake   (SYN, SYN-ACK, ACK)
2. TLS handshake   (this note)
3. HTTP request and response, now encrypted
```

### TLS Handshake
- It is the process of establishing the secure connection between the client and server
- It consist of :
1. `Client hello`
   - Client share its supported TLS version
   - It shares its cipher suites (encryption option)
   - It also share its security parameters
2. `Server hello`
   - Selects TLS version and cipher suite.
   - Sends its digital certificate
3. `Certificate verification`
   - Checks the certificate validity
   - Verifies trusted CA
   - Checks the domain name
4. `Establish secrets`
   - Both sides exchange keys 
   - Establish their cryptographic secrets 
   - Also generate the session keys 
5. `Secure session`
   - TLS connection is established
   - Encrypted communication takes place
6. `Data protected`
   - Data is encrypted 
   - Starts the secure HTTP communication

### Encryption
Two types of encryption
1. Symmetric Encryption
- It uses a single key for encryption and decryption
- It is faster and great for bulk data
2. Asymmetric Encryption
- It uses a pair of different keys i.e. `Private` and `Public` keys
- Public key can be shared openly and to be used for encryption.
- Private key is to be kept secret and to be used for decryption
- It is slower and secure.\
\
**In TLS handshake, asymmetric handles the secret and symmetric does the work for actual browsing.**

## Worked Example

```bash
curl -vI https://ginandjuice.shop
```
**Output:**
```
* Host ginandjuice.shop:443 was resolved.
* IPv6: (none)
* IPv4: 34.249.203.140, 34.246.169.176
*   Trying 34.249.203.140:443...
*   Trying 34.246.169.176:443...
* ALPN: curl offers h2,http/1.1
* TLSv1.3 (OUT), TLS handshake, Client hello (1):
* SSL Trust Anchors:
*   CAfile: /etc/ssl/certs/ca-certificates.crt
*   CApath: /etc/ssl/certs
* TLSv1.3 (IN), TLS handshake, Server hello (2):
* TLSv1.2 (IN), TLS handshake, Certificate (11):
* TLSv1.2 (IN), TLS handshake, Server key exchange (12):
* TLSv1.2 (IN), TLS handshake, Server finished (14):
* TLSv1.2 (OUT), TLS handshake, Client key exchange (16):
* TLSv1.2 (OUT), TLS change cipher, Change cipher spec (1):
* TLSv1.2 (OUT), TLS handshake, Finished (20):
* TLSv1.2 (IN), TLS handshake, Finished (20):
* SSL connection using TLSv1.2 / ECDHE-RSA-AES128-GCM-SHA256 / secp256r1 / rsaEncryption
* ALPN: server accepted h2
* Server certificate:
*   subject: CN=ginandjuice.shop
*   start date: Oct 24 00:00:00 2026 GMT
*   expire date: May  9 23:59:59 2027 GMT
*   issuer: C=US; O=Amazon; CN=Amazon RSA 2048 M01
*   Certificate level 0: Public key type RSA (2048/112 Bits/secBits), signed using sha256WithRSAEncryption
*   Certificate level 1: Public key type RSA (2048/112 Bits/secBits), signed using sha256WithRSAEncryption
*   Certificate level 2: Public key type RSA (2048/112 Bits/secBits), signed using sha256WithRSAEncryption
*   subjectAltName: "ginandjuice.shop" matches cert's "ginandjuice.shop"
* SSL certificate verified via OpenSSL.
* Established connection to ginandjuice.shop (34.249.203.140 port 443) from 172.26.27.142 port 45290
* using HTTP/2
* [HTTP/2] [1] OPENED stream for https://ginandjuice.shop/
* [HTTP/2] [1] [:method: HEAD]
* [HTTP/2] [1] [:scheme: https]
* [HTTP/2] [1] [:authority: ginandjuice.shop]
* [HTTP/2] [1] [:path: /]
* [HTTP/2] [1] [user-agent: curl/8.18.0]
* [HTTP/2] [1] [accept: */*]
> HEAD / HTTP/2
> Host: ginandjuice.shop
> User-Agent: curl/8.18.0
> Accept: */*
>
* Request completely sent off
< HTTP/2 405
HTTP/2 405
< date: Fri, 18 Dec 2026 07:36:18 GMT
date: Fri, 18 Dec 2026 07:36:18 GMT
< content-type: application/json; charset=utf-8
content-type: application/json; charset=utf-8
< content-length: 20
content-length: 20
< set-cookie: AWSALB=S2PUE+nPXYIMgAsuBnIqBmY5q9mz+78i0jLIF3Yo0pT2ho5TzbNGBY6a/UtfogrF8xUrI0dse9YNK5q8SnFo5vImW80NR0w1EJdEt79U/20dy6pekisX4w3uf7jD; Expires=Fri, 25 Dec 2026 07:36:18 GMT; Path=/
set-cookie: AWSALB=S2PUE+nPXYIMgAsuBnIqBmY5q9mz+78i0jLIF3Yo0pT2ho5TzbNGBY6a/UtfogrF8xUrI0dse9YNK5q8SnFo5vImW80NR0w1EJdEt79U/20dy6pekisX4w3uf7jD; Expires=Fri, 25 Dec 2026 07:36:18 GMT; Path=/
< set-cookie: AWSALBCORS=S2PUE+nPXYIMgAsuBnIqBmY5q9mz+78i0jLIF3Yo0pT2ho5TzbNGBY6a/UtfogrF8xUrI0dse9YNK5q8SnFo5vImW80NR0w1EJdEt79U/20dy6pekisX4w3uf7jD; Expires=Fri, 25 Dec 2026 07:36:18 GMT; Path=/; SameSite=None; Secure
set-cookie: AWSALBCORS=S2PUE+nPXYIMgAsuBnIqBmY5q9mz+78i0jLIF3Yo0pT2ho5TzbNGBY6a/UtfogrF8xUrI0dse9YNK5q8SnFo5vImW80NR0w1EJdEt79U/20dy6pekisX4w3uf7jD; Expires=Fri, 25 Dec 2026 07:36:18 GMT; Path=/; SameSite=None; Secure
< allow: GET
allow: GET
< set-cookie: session=FIvu4AGoic1Q43CtSmwldS1SRtgNB2jX; Path=/; Secure; HttpOnly; SameSite=None
set-cookie: session=FIvu4AGoic1Q43CtSmwldS1SRtgNB2jX; Path=/; Secure; HttpOnly; SameSite=None
< x-backend: 8228dbb8-216e-4792-90c3-4a59137400d9
x-backend: 8228dbb8-216e-4792-90c3-4a59137400d9
< x-frame-options: SAMEORIGIN
x-frame-options: SAMEORIGIN
<

* Connection #0 to host ginandjuice.shop:443 left intact
```

```bash
openssl s_client -connect example.com:443 -servername example.com </dev/null 2>/dev/null | openssl x509 -noout -subject -issuer -dates
```
**Output:**
```
subject=CN=example.com
issuer=C=US, O=SSL Corporation, CN=Cloudflare TLS Issuing ECC CA 3
notBefore=Nov 24 23:48:34 2026 GMT
notAfter=Feb 22 23:53:08 2027 GMT
```

- `issuer` = who issued the certificate. `notBefore` / `notAfter` = its validity period.
- The TLS version and cipher suite also show in the `curl -v` output.

## Security Threat Relevance
- **HTTPS doesn't mean a site is trustworthy.** It only means the connection is encrypted. Phishing sites use it too.
- **Browser certificate warnings** (expired, self-signed, wrong domain) mean don't proceed.
- **Man-in-the-middle:** an attacker can present a fake certificate. Tools like Burp Suite do this on purpose in a lab by installing their own CA.
- **Old versions and weak ciphers** (SSL, TLS 1.0/1.1) are vulnerabilities. Servers should disable them.

## Cybersecurity Relevance
- HTTPS is more secure for confidential data compared to HTTP connections
- **Analysts can still see** a lot of an encrypted connection: the destination, who issued the certificate, which TLS version is used, and traffic behavior. They can't see the content.