# HTTP/HTTPS

## Core Concept 
- HTTP stands for Hyper Text Transfer Protocol
- HTTPS stands for Hyper Text Transfer Protocol Secure
- HTTPS = HTTP + Encryption with TLS(**Transport Layer Security**)
- It is used by browsers(clients) to communicate with Websites/Webserver
- HTTP/HTTPS communication works at `Application Layer` of TCP/IP model as follows:
```
Client ----> HTTP Request ----> 
                                Web Server (Processing)
       <---- HTTP Response <----
```

### HTTP Request 
- It is request message sent by client for web server to connect
- It usually consists of `Request Line` and `Headers`
```
GET / HTTP/1.1
Host: google.com
User-Agent: curl/8.6.0 
Accept: */*
```
- Request Line = Method / Path/Version
- **Headers** = `Name: value` pairs with extra info (which site, which client software, accepted formats, cookies).
- **Body** (optional) = data sent with the request, e.g. form data in a POST.

### HTTP Response
- It is reply message sent by web server for client 
- It consists of `Status Line`, `Header` and `Body`
```
HTTP/1.1 200 OK
Content-Type: text/html
Set-cookie: session=abc123

<html>....</html>
```
- Status Line = HTTP Version + Status Code + Status Message
- header = Content Type / Cache-control / Set-cookie
- Body = HTML/JSON/CSS/PNG/JPG

### HTTP Methods
- Commands for various operations such as

|Method|Purpose|
|---|---|
|GET|To retrieve any information|
|POST|To send any data to the web server|
|PUT| To replace a resource|
|DELETE|To remove a data|
|PATCH| To update a resource|

### HTTP Status Code
- 200 OK --> Request successful
- 301  --->  The resource is moved permanently
- 302 UNAUTHORIZED ---> User not logged in
- 400 BAD REQUEST ---> Invalid request
- 404 NOT FOUND ---> Resource missing
- 403 FORBIDDEN ---> Access denied
- 500 SERVER ERROR ---> Server Internal Problem

## Worked Example
```
curl -i http://testfire.net
```
```
HTTP/1.1 200 OK
Server: Apache-Coyote/1.1
Set-Cookie: JSESSIONID=7E4F1FC9346A01AC54C5F9E3611F20AB; Path=/; HttpOnly
Content-Type: text/html;charset=ISO-8859-1
Transfer-Encoding: chunked
Date: Fri, 18 Dec 2026 12:33:22 GMT


<!-- BEGIN HEADER -->
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">

<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en" >
......
```

```
curl -i https://ginandjuice.shop
```

```
HTTP/2 200
date: Fri, 18 Dec 2026 12:33:32 GMT
content-type: text/html; charset=utf-8
content-length: 10487
set-cookie: AWSALB=HpXs4r1ohTOtsJBUzQjxWCXJkG53cRK0P8Ze9VVhNcABnar8DSLdyhVwc9qF5r6fapaFJagXhqpR8Huq7+wAIEa26CoDeVcPLLBqG/PJrpEOTNCqeJctMuX0b1Ml; Expires=Fri, 25 Dec 2026 12:33:32 GMT; Path=/
set-cookie: AWSALBCORS=HpXs4r1ohTOtsJBUzQjxWCXJkG53cRK0P8Ze9VVhNcABnar8DSLdyhVwc9qF5r6fapaFJagXhqpR8Huq7+wAIEa26CoDeVcPLLBqG/PJrpEOTNCqeJctMuX0b1Ml; Expires=Fri, 25 Dec 2026 12:33:32 GMT; Path=/; SameSite=None; Secure
set-cookie: session=tMsu3YShN3100Yd0v7Arj2MSxXn951iA; Path=/; Secure; HttpOnly; SameSite=None
x-backend: 006de83a-60b8-4c3d-b671-037e1ab63638
x-frame-options: SAMEORIGIN


<!DOCTYPE html>
<html>
<!--LAB_HEAD_START-->
.....
```

- `-i` shows the response headers along with the body. `-v` also shows the request that curl sent.
- The first line is the **status line**. The headers come next, then a blank line, then the HTML body.
- Both sites are demo targets built for practice. Plain requests like these are fine, but check their rules before running scanners or attacks.

## Security Relevance
- **HTTP is plain text.** Anyone on the path can read or change it (for example after ARP spoofing). HTTPS encrypts it.
- **HTTPS protects the connection, not the site.** Phishing sites can use HTTPS too.
- **Cookies matter:** a stolen session cookie (`Set-Cookie`) can mean a hijacked login.

## Cybersecurity Relevance
- **Status codes in logs** tell a story: lots of 404s can mean scanning, 401/403 can mean probing, 500s can mean a crashing app.
- Many important tools rely on HTTP/HTTPS knowledge such as 
   Wireshark 
   Browser developer tools
   Burp Suite
   Web application testing tools
   Curl