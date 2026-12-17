# HTTP/HTTPS

## Core Concept 
- HTTP stands for Hyper Text Transfer Protocol
- HTTPS stands for Hyper Text Transfer Protocol Secure
- HTTPS = HHTP + Encryption with TLS(**Transport Layer Security**)
- It is used by browsers(clients) to communicate with Websites/Webserver
- HTTP/HTTPS communication works at `Application Layer` of TCP/IP model as follows:
```
Client ----> HTTP Request ----> 
                                Web Server (Processing)
       <---- HTTP Response <----
```

### HTTP Request 
- It is request message send by client for web server to connect
- It usually consist of `Request Line` and `Headers`
```
GET / HTTP/1.1
Host: google.com
User-Agent: Brave/3.4 
```
- Request Line = Method / Path / Version
- Header = Target website + Client software detail

### HTTP Response
- It is reply message send by web server for client 
- It consist odf `Status Line`, `Header` and `Body`
```
HTTP/1.1 200 OK
Content Type: text/html
HTML Content
```
- Status Line = Path/Version + Status Code + Status Message
- header = Content Type / Cache-control / Set-cookie
- Body = HTML/JSON/CSS/PNG/JPG

### HTTP Methods
- Commands for various operations such as
|Method|Purpose|
|---|---|
|GET|To retrieve any information|
|POST|To send any data to the web server|
|PUT| To update a resource|
|DELETE|To remove a data|
|PATCH| To partially update a resource|

### HTTP Status Code
- 200 OK --> Request successful
- 404 NOT FOUND ---> Resopurce missing
- 403 Forbidden ---> Access denied
- 500 SERVER ERROR ---> Server Internal Problem

## Worked Example
```
curl http://testfire.net
```
```
curl https://ginandjuice.shop
```
curl -i http://testfire.net
```
curl -i https://ginandjuice.shop
```

## Cybersecurity Relevance
- Many important tools rely on HTTP/HTTPS knowledge such as 
   Wireshark 
   Browser developer tools
   Burp Suite
   Web application testing tools
   Curl