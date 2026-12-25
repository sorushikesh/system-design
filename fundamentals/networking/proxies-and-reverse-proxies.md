# Proxies and Reverse Proxies

------------------------------------------------------------------------

## 1. What Is a Proxy?

A **proxy is an intermediate server between a client and another
server**. Instead of communicating directly with the destination, the
client sends its request to the proxy. The proxy forwards the request
and returns the response.

### Example

Imagine an office where employees cannot access the internet directly.
Every employee sends internet requests through the company's proxy
server. The proxy checks the request and then forwards allowed requests
to the website.

![Proxy Workflow](../../images/proxy-workflow.png)

There are two main types:

-   **Forward proxy:** represents the client.
-   **Reverse proxy:** represents the server.

------------------------------------------------------------------------


## 2. Forward Proxy

### 2.1 What is a forward proxy?

A forward proxy sits between clients and the internet. The client is
configured to send its outgoing requests to the proxy. The proxy then
contacts the destination server.

The destination normally sees the proxy's IP address as the network
source, rather than the client's IP address. However, a proxy can
disclose the original IP through HTTP headers, so hiding the client's
identity is not guaranteed.

### 2.2 Real-world example

A company has 100 employees. It wants to block certain websites, monitor
internet usage and control outgoing traffic. The company configures all
employee computers to use a forward proxy.

![Forward Proxy](../../images/forward-proxy.png)

### 2.3 Why use a forward proxy?

| Use Case          | Explanation                                          |
|-------------------|------------------------------------------------------|
| Website filtering | Block selected websites or categories                |
| Access control    | Allow only approved destinations                     |
| Monitoring        | Record outgoing requests                             |
| Privacy           | Present the proxy's network address to destinations  |
| Caching           | Reuse cached copies of frequently downloaded content |
| Security          | Inspect outgoing traffic for threats                 |


### 2.4 How HTTPS works through a forward proxy

HTTPS traffic is encrypted. A normal forward proxy cannot read the
encrypted HTTP request or response.

The client uses the HTTP `CONNECT` method to ask the proxy to open a TCP
tunnel to the destination.

Example:

``` http
CONNECT www.google.com:443 HTTP/1.1
Host: www.google.com:443
```

The proxy opens the connection and replies:

``` http
HTTP/1.1 200 Connection Established
```

The browser and destination then perform the TLS handshake through the
tunnel.

![HTTPS through a forward proxy](../../images/forward-proxy-https-connect.png)

In normal CONNECT tunneling, the proxy can see the destination host and
port, but not the encrypted URL path or HTTP content.

### 2.5 TLS interception

Some organizations need to inspect HTTPS content. They may configure a
corporate proxy to terminate the browser's TLS connection and create a
second TLS connection to the real website.

The organization installs its trusted corporate CA certificate on
employee devices. The proxy presents certificates trusted by those
devices and can inspect the decrypted traffic.

This is called **TLS interception**. It is different from ordinary
CONNECT tunneling.

### 2.6 Explicit proxy vs transparent proxy


| Type              | Explanation                                     | Example                |
|-------------------|-------------------------------------------------|------------------------|
| Explicit proxy    | The client is configured with the proxy address | Browser proxy settings |
| Transparent proxy | The network redirects traffic to the proxy      | Network gateway        |


### 2.7 Forward proxy in Java

A Java application may need to use a corporate proxy when calling
external APIs.

JVM-level configuration:

``` bash
java \
  -Dhttps.proxyHost=proxy.company.com \
  -Dhttps.proxyPort=3128 \
  -jar application.jar
```

Per-client configuration using Java `HttpClient`:

``` java
HttpClient client = HttpClient.newBuilder()
    .proxy(
        ProxySelector.of(
            new InetSocketAddress("proxy.company.com", 3128)
        )
    )
    .build();
```

Common forward proxy products include Squid and Privoxy.

------------------------------------------------------------------------


## 3. Reverse Proxy

### 3.1 What is a reverse proxy?

A reverse proxy sits in front of backend servers. Clients send requests
to the reverse proxy, and it forwards each request to an appropriate
backend.

The client uses the public address of the proxy and does not need to
know the internal addresses or number of backend servers.

### 3.2 Real-world example

Suppose two Spring Boot instances run the same application:

``` text
Application 1: 10.0.1.11:8080
Application 2: 10.0.1.12:8080
```

The public application URL is:

``` text
https://api.example.com
```

Nginx receives requests at the public address and forwards them to one
of the Spring Boot instances.

![Reverse Proxy](../../images/reverse_proxy.png)

### 3.3 What does a reverse proxy provide?


| Feature             | Explanation                                      |
|---------------------|--------------------------------------------------|
| Load balancing      | Distributes requests across backend instances    |
| TLS termination     | Handles public HTTPS connections                 |
| Routing             | Sends requests to services based on host or path |
| Caching             | Stores selected responses                        |
| Compression         | Compresses responses                             |
| Rate limiting       | Limits request rates                             |
| Health checking     | Detects unhealthy backend instances              |
| Centralised logging | Collects request information in one place        |


### 3.4 Load balancing

Suppose three identical application instances are available. The reverse
proxy can distribute incoming requests across them.

![Reverse proxy load balancing](../../images/reverse-proxy-load-balancing.png)

Common algorithms:

| Algorithm            | Explanation                                              |
|----------------------|----------------------------------------------------------|
| Round Robin          | Selects servers in rotation                              |
| Weighted Round Robin | Sends a larger share to servers with higher weights      |
| Least Connections    | Prefers the server with fewer active connections         |
| IP Hash              | Uses the client IP to select a server                    |
| Consistent Hashing   | Uses a key to provide relatively stable server selection |


For example, if Server A has 10 active connections, Server B has 3 and
Server C has 7, a least-connections algorithm will generally select
Server B.

Health checking is used to detect failed or unhealthy backends and stop
sending new traffic to them. The exact health-check behaviour depends on
the proxy and its configuration.

------------------------------------------------------------------------

## 4. Forward Proxy vs Reverse Proxy

![Forward proxy vs reverse proxy](../../images/forward-vs-reverse-proxy.png)


| Aspect             | Forward Proxy                 | Reverse Proxy           |
|--------------------|-------------------------------|-------------------------|
| Represents         | Client                        | Server                  |
| Main position      | In front of clients           | In front of servers     |
| Main purpose       | Control outgoing traffic      | Manage incoming traffic |
| Hides or abstracts | Client network identity       | Backend infrastructure  |
| Configured by      | Client or client organisation | Server owner            |
| Examples           | Squid                         | Nginx, HAProxy          |


------------------------------------------------------------------------


## 5. Nginx as a Reverse Proxy

### 5.1 What is Nginx?

Nginx is a web server that is also widely used as a reverse proxy and
load balancer. It can serve static files, terminate TLS and forward
requests to application servers.

### 5.2 Nginx architecture

Nginx uses an event-driven, asynchronous architecture. A master process
manages worker processes. Each worker uses an event loop and
non-blocking I/O to handle many connections efficiently.

![Nginx architecture](../../images/nginx-architecture.png)

The master process reads and validates configuration, starts workers and
manages them. Worker processes accept connections, process requests and
communicate with backend servers.

On Linux, Nginx commonly uses `epoll` to monitor many connections
efficiently.

### 5.3 Basic reverse proxy configuration

Assume two Spring Boot instances:

``` text
10.0.1.11:8080
10.0.1.12:8080
```

Example Nginx configuration:

``` nginx
upstream app_backend {
    least_conn;

    server 10.0.1.11:8080;
    server 10.0.1.12:8080;

    keepalive 32;
}

server {
    listen 80;
    server_name api.example.com;

    location / {
        proxy_pass http://app_backend;

        proxy_http_version 1.1;
        proxy_set_header Connection "";

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_connect_timeout 2s;
        proxy_read_timeout 30s;
    }
}
```

### 5.4 Important Nginx directives


| Directive               | Purpose                                                     |
|-------------------------|-------------------------------------------------------------|
| `upstream`              | Defines a backend server group                              |
| `least_conn`            | Selects a backend with fewer active connections             |
| `server`                | Defines a backend address                                   |
| `proxy_pass`            | Forwards the request to the backend                         |
| `proxy_set_header`      | Sets headers sent to the backend                            |
| `keepalive`             | Allows reuse of upstream connections                        |
| `proxy_connect_timeout` | Limits the time allowed to establish the backend connection |
| `proxy_read_timeout`    | Limits the time between successive reads from the backend   |


**Important:** `proxy_read_timeout` is not necessarily the maximum total
duration of a request. It measures the time between successive read
operations.

### 5.5 Path-based routing

Suppose three Spring Boot services run on different ports:

``` text
Order Service:   localhost:8081
Payment Service: localhost:8082
User Service:    localhost:8083
```

Nginx can expose them through one domain:

``` nginx
server {
    listen 80;
    server_name api.example.com;

    location /orders/ {
        proxy_pass http://localhost:8081;
    }

    location /payments/ {
        proxy_pass http://localhost:8082;
    }

    location /users/ {
        proxy_pass http://localhost:8083;
    }
}
```

![Nginx path-based routing](../../images/nginx-path-based-routing.png)

**Important URI detail:** The trailing slash in `proxy_pass` changes how
Nginx forwards the path.

``` nginx
location /orders/ {
    proxy_pass http://localhost:8081;
}
```

A request for `/orders/123` is forwarded as `/orders/123`.

But:

``` nginx
location /orders/ {
    proxy_pass http://localhost:8081/;
}
```

The matching `/orders/` prefix is replaced, so `/orders/123` is
forwarded as `/123`.

### 5.6 Nginx load balancing methods

  --------------------------------------------------------------------------------
  Method                  Configuration                    Explanation
  ----------------------- -------------------------------- -----------------------
  Round Robin             Default                          Distributes requests in
                                                           rotation

  Weighted                `weight=3`                       Gives a server a larger
                                                           share

  Least Connections       `least_conn`                     Prefers fewer active
                                                           connections

  IP Hash                 `ip_hash`                        Uses client IP for
                                                           affinity

  Consistent Hash         `hash $request_uri consistent`   Routes based on a hash
                                                           key
  --------------------------------------------------------------------------------

Example:

``` nginx
upstream app_backend {
    server 10.0.1.11:8080 weight=3;
    server 10.0.1.12:8080 weight=1;
}
```

Under weighted round-robin scheduling, the first server receives
approximately three times the share of requests as the second, assuming
both remain available.

Open-source Nginx primarily uses passive health checks. Active health
checks are available in Nginx Plus.

## 6. HAProxy as a Reverse Proxy

### 6.1 What is HAProxy?

HAProxy stands for **High Availability Proxy**. It is specialised in
proxying and load balancing.

Common uses include:

-   HTTP load balancing.
-   TCP load balancing.
-   Health checking.
-   Connection management.
-   High-availability traffic routing.

### 6.2 HAProxy configuration structure

HAProxy configuration has four main sections:

![HAProxy configuration structure](../../images/haproxy-configuration-structure.png)

  Section      Explanation
  ------------ -------------------------------------------
  `global`     Overall process settings
  `defaults`   Common settings such as timeouts
  `frontend`   Defines where client requests arrive
  `backend`    Defines destination servers and balancing

### 6.3 Basic HAProxy configuration

Assume two Spring Boot servers:

``` text
10.0.1.11:8080
10.0.1.12:8080
```

Example:

``` haproxy
global
    log /dev/log local0
    maxconn 20000

defaults
    mode http
    log global
    option httplog

    timeout connect 2s
    timeout client 30s
    timeout server 30s

frontend http_in
    bind *:80
    default_backend app_servers

backend app_servers
    balance leastconn

    option httpchk GET /actuator/health
    http-check expect status 200

    server app1 10.0.1.11:8080 check inter 2s fall 3 rise 2
    server app2 10.0.1.12:8080 check inter 2s fall 3 rise 2
```

### 6.4 Understand frontend and backend

Frontend:

``` haproxy
frontend http_in
    bind *:80
    default_backend app_servers
```

This tells HAProxy to listen on port 80 and send requests to the
`app_servers` backend by default.

Backend:

``` haproxy
backend app_servers
    balance leastconn
    server app1 10.0.1.11:8080 check
    server app2 10.0.1.12:8080 check
```

This defines two application servers and uses least-connections
balancing.

### 6.5 Active health checking

Suppose Spring Boot exposes:

``` http
GET /actuator/health
```

A healthy application commonly responds:

``` json
{
  "status": "UP"
}
```

HAProxy can periodically call this endpoint.

``` haproxy
server app1 10.0.1.11:8080 check inter 2s fall 3 rise 2
```

  Setting      Meaning
  ------------ ----------------------------------------------------------
  `check`      Enables health checking
  `inter 2s`   Checks every two seconds
  `fall 3`     Marks the server down after three consecutive failures
  `rise 2`     Marks it healthy after two consecutive successful checks

A health check helps HAProxy stop sending new requests to an unhealthy
server. The health endpoint should represent the health needed for
traffic to be served, and its security and dependency checks should be
designed carefully.

### 6.6 ACL-based routing

HAProxy can route requests based on URL paths.

``` haproxy
frontend http_in
    bind *:80

    acl is_orders path_beg /orders
    acl is_payments path_beg /payments

    use_backend order_servers if is_orders
    use_backend payment_servers if is_payments

    default_backend app_servers

backend order_servers
    balance roundrobin
    server order1 10.0.1.11:8080 check

backend payment_servers
    balance roundrobin
    server payment1 10.0.1.12:8080 check

backend app_servers
    server app1 10.0.1.13:8080 check
```

Requests beginning with `/orders` go to the order backend. Requests
beginning with `/payments` go to the payment backend. Other requests go
to the default backend.

### 6.7 HAProxy Layer 4 TCP mode

HAProxy supports Layer 4 TCP proxying. It can distribute TCP connections
without understanding application-level HTTP requests.

Example for TCP connections to database endpoints:

``` haproxy
frontend mongo_in
    mode tcp
    bind *:27017
    default_backend mongo_nodes

backend mongo_nodes
    mode tcp
    balance roundrobin

    server mongo1 10.0.2.11:27017 check
    server mongo2 10.0.2.12:27017 check
```

HAProxy forwards TCP connections. It does not inspect MongoDB queries or
understand their meaning. Database topology, driver behaviour and
database-specific routing requirements still matter.

## 7. Nginx vs HAProxy

  -----------------------------------------------------------------------
  Feature                 Nginx                   HAProxy
  ----------------------- ----------------------- -----------------------
  Primary role            Web server and reverse  Dedicated proxy and
                          proxy                   load balancer

  Static files            Excellent support       Not its primary purpose

  Layer 4                 Supported through       Supported
                          stream module           

  Layer 7                 Supported               Supported

  Active health checks    Available in Nginx Plus Available in open
                                                  source

  Passive health checks   Supported               Supported

  Load balancing          Good                    Rich feature set

  Caching                 Built-in proxy cache    Limited caching support

  Configuration           Block-based             Section-based

  Statistics              Status module and Plus  Built-in statistics
                          features                interface
  -----------------------------------------------------------------------

### When should you choose Nginx?

Choose Nginx when you need to:

-   Serve static files.
-   Terminate TLS.
-   Route requests by domain or path.
-   Use a web server and reverse proxy together.
-   Perform straightforward load balancing.

### When should you choose HAProxy?

Choose HAProxy when you need:

-   Advanced load balancing.
-   Active health checks.
-   TCP load balancing.
-   Detailed connection statistics.
-   Sophisticated traffic management.

**Practical guidance:** A normal Spring Boot application with a few
backend instances can use Nginx as its reverse proxy. HAProxy is a
strong alternative when advanced load balancing and health checking are
central requirements. You do not need both unless the architecture has a
clear reason for using them.

## 8. SSL/TLS Termination at the Proxy Layer

### 8.1 Understand HTTPS first

HTTPS uses TLS to encrypt communication between a client and a server.

Without a terminating proxy, the application itself may handle the TLS
handshake:

``` text
Browser -- HTTPS --> Spring Boot
```

When a reverse proxy handles the public TLS connection, the architecture
changes:

``` text
Browser -- HTTPS --> Nginx -- HTTP --> Spring Boot
```

This is called **TLS termination**.

### 8.2 What happens during TLS termination?

1.  The client connects to the proxy using HTTPS.
2.  The proxy performs the TLS handshake.
3.  The proxy decrypts the incoming request.
4.  The proxy forwards the request to the backend.
5.  The backend returns a response.
6.  The proxy encrypts the response.
7.  The proxy sends the HTTPS response to the client.

![TLS termination flow](../../images/tls-termination-flow.png)

The backend connection is plain HTTP in this example. Whether that is
acceptable depends on network boundaries, threat model and security
requirements.

### 8.3 Why terminate TLS at the proxy?

  -----------------------------------------------------------------------
  Benefit                             Explanation
  ----------------------------------- -----------------------------------
  Central certificate management      Manage public certificates in one
                                      place

  Reduced backend TLS work            Proxy handles public TLS handshakes

  Simpler application configuration   Backend may use HTTP internally

  Layer 7 visibility                  Proxy can inspect HTTP paths and
                                      headers

  Central security policy             Apply consistent TLS settings at
                                      the edge
  -----------------------------------------------------------------------

### 8.4 Three TLS deployment models

#### Model A: TLS termination

The proxy decrypts client HTTPS traffic and forwards plain HTTP to the
backend.

![TLS termination](../../images/tls-model-a-termination.png)

Example:

``` text
Browser -- HTTPS --> Nginx -- HTTP --> Spring Boot
```

The backend does not need a TLS certificate for this particular
connection.

Use this only when the internal network and security requirements permit
unencrypted backend traffic.

#### Model B: TLS passthrough

The proxy forwards the encrypted TLS connection without decrypting it.

![TLS passthrough](../../images/tls-model-b-passthrough.png)

The backend owns the certificate and performs the TLS handshake with the
client. The proxy cannot inspect HTTP paths or headers.

#### Model C: TLS re-encryption

The proxy terminates the client's TLS connection and creates a separate
TLS connection to the backend.

![TLS re-encryption](../../images/tls-model-c-re-encryption.png)

There are two separate TLS sessions:

-   Client to proxy.
-   Proxy to backend.

The proxy can inspect HTTP traffic and the backend connection remains
encrypted.

### 8.5 Compare the three models

  -----------------------------------------------------------------------
  Feature           Termination       Passthrough       Re-encryption
  ----------------- ----------------- ----------------- -----------------
  Client-to-proxy   Yes               Yes               Yes
  TLS                                                   

  Proxy decrypts    Yes               No                Yes
  traffic                                               

  Backend           HTTP              TLS stream        HTTPS
  connection                                            

  Proxy can inspect Yes               No                Yes
  HTTP                                                  

  Backend           Not needed for    Required          Required
  certificate       this connection                     

  Proxy certificate Required          Not required      Required
  -----------------------------------------------------------------------

For financial or payment systems, re-encryption is often preferred when
internal encryption is required. Mutual TLS (mTLS) can provide
additional authentication: the backend verifies the proxy's client
certificate, and the proxy verifies the backend's server certificate.

The exact design should follow the organisation's security and
compliance requirements.

### 8.6 Simplified TLS 1.3 handshake

![Simplified TLS 1.3 handshake](../../images/tls-1-3-handshake.png)

The client and server negotiate TLS parameters and establish shared
session keys. The client validates the certificate chain and hostname
before trusting the server.

### 8.7 What is SNI?

SNI means **Server Name Indication**.

Suppose one Nginx server hosts:

``` text
api.example.com
shop.example.com
admin.example.com
```

All domains may point to the same IP address. During the TLS handshake,
the client includes the hostname using SNI. Nginx uses that hostname to
select the appropriate certificate.

### 8.8 TLS termination in Nginx

Assume:

``` text
Domain: api.example.com
Spring Boot: localhost:8080
Certificate: /etc/nginx/certs/fullchain.pem
Private key: /etc/nginx/certs/privkey.pem
```

Example configuration:

``` nginx
upstream app_backend {
    server localhost:8080;
}

server {
    listen 443 ssl;
    server_name api.example.com;

    ssl_certificate /etc/nginx/certs/fullchain.pem;
    ssl_certificate_key /etc/nginx/certs/privkey.pem;

    ssl_protocols TLSv1.2 TLSv1.3;

    location / {
        proxy_pass http://app_backend;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto https;
    }
}

server {
    listen 80;
    server_name api.example.com;

    return 301 https://$host$request_uri;
}
```

For a request to `https://api.example.com/users`:

1.  The browser establishes HTTPS with Nginx.
2.  Nginx presents its certificate.
3.  Nginx decrypts the request.
4.  Nginx forwards the request to Spring Boot using HTTP.
5.  Spring Boot processes the request.
6.  Nginx encrypts the response and returns it to the browser.

### 8.9 TLS termination in HAProxy

Example:

``` haproxy
global
    log /dev/log local0

defaults
    mode http
    timeout connect 2s
    timeout client 30s
    timeout server 30s

frontend https_in
    bind *:443 ssl crt /etc/haproxy/certs/api.example.com.pem alpn h2,http/1.1

    http-request set-header X-Forwarded-Proto https
    http-request set-header X-Forwarded-Port 443

    default_backend app_servers

frontend http_in
    bind *:80
    http-request redirect scheme https code 301

backend app_servers
    balance leastconn
    server app1 10.0.1.11:8080 check
    server app2 10.0.1.12:8080 check
```

The HAProxy PEM file typically contains the certificate chain followed
by the private key. Protect this file carefully.

### 8.10 TLS passthrough in HAProxy

``` haproxy
frontend tls_in
    mode tcp
    bind *:443
    default_backend tls_servers

backend tls_servers
    mode tcp
    balance roundrobin

    server app1 10.0.1.11:8443 check
    server app2 10.0.1.12:8443 check
```

HAProxy forwards the encrypted TCP stream. Spring Boot or another
backend TLS server performs the TLS handshake.

### 8.11 TLS re-encryption in Nginx

``` nginx
location / {
    proxy_pass https://app_backend;

    proxy_ssl_verify on;
    proxy_ssl_trusted_certificate /etc/nginx/certs/internal-ca.pem;
    proxy_ssl_server_name on;
}
```

-   `proxy_pass https://...` uses TLS to the backend.
-   `proxy_ssl_verify on` enables backend certificate verification.
-   `proxy_ssl_trusted_certificate` identifies the trusted CA.
-   `proxy_ssl_server_name on` enables SNI for the backend connection.

In production, configure the backend TLS server name so that it matches
the certificate hostname.

### 8.12 Certificate management

Important operational practices:

1.  Automate certificate issuance and renewal.
2.  Monitor certificate expiry.
3.  Protect private keys with strict permissions or a secrets manager.
4.  Disable obsolete TLS versions.
5.  Use appropriate cryptographic settings.
6.  Validate proxy configuration before reloading.
7.  Use HSTS only after confirming HTTPS is correctly configured.
8.  Consider OCSP stapling where supported and appropriate.

Let's Encrypt can issue and renew certificates using ACME.

For Nginx:

``` bash
nginx -t
nginx -s reload
```

The first command validates the configuration. The second performs a
graceful reload.

## 9. Spring Boot Behind a Terminating Proxy

This is especially important for Java and Spring Boot developers.

### 9.1 The problem

Suppose the user accesses:

``` text
https://api.example.com/users
```

Nginx terminates TLS and forwards the request to Spring Boot using HTTP.

``` text
Browser -- HTTPS --> Nginx -- HTTP --> Spring Boot
```

Spring Boot sees the connection from Nginx as HTTP. Without
forwarded-header processing, the application may see:

``` java
request.getScheme();     // "http"
request.isSecure();      // false
request.getRemoteAddr(); // Proxy IP
```

This can cause:

-   Redirects generated with `http://` instead of `https://`.
-   Incorrect absolute URLs.
-   Incorrect secure-cookie behaviour.
-   Incorrect client IP information.

### 9.2 What are forwarded headers?

The proxy can send headers describing the original client request.

  Header                Purpose                    Example
  --------------------- -------------------------- -------------------
  `X-Forwarded-For`     Original client IP chain   `203.0.113.9`
  `X-Forwarded-Proto`   Original protocol          `https`
  `X-Forwarded-Host`    Original hostname          `api.example.com`
  `X-Forwarded-Port`    Original port              `443`

Example request:

``` http
GET /users HTTP/1.1
Host: api.example.com
X-Forwarded-For: 203.0.113.9
X-Forwarded-Proto: https
X-Forwarded-Host: api.example.com
X-Forwarded-Port: 443
```

### 9.3 Spring Boot configuration

In `application.properties`:

``` properties
server.forward-headers-strategy=framework
```

Spring's forwarded-header processing uses the forwarded information to
reconstruct the original request details.

Spring Boot also supports:

``` properties
server.forward-headers-strategy=native
```

This delegates forwarded-header handling to the embedded server, where
supported.

  Value         Meaning
  ------------- ------------------------------------------
  `none`        Ignore forwarded headers
  `native`      Use embedded-server support
  `framework`   Use Spring's forwarded-header processing

### 9.4 Request flow

![Forwarded headers request flow](../../images/spring-boot-forwarded-headers-flow.png)

### 9.5 Security: trust only known proxies

Never blindly trust `X-Forwarded-*` headers from every client.

An attacker may directly call the application and send a fake header:

``` http
X-Forwarded-For: 192.168.1.100
X-Forwarded-Proto: https
```

Recommended protections:

1.  Allow backend traffic only from trusted proxy networks.
2.  Configure the proxy to overwrite untrusted forwarded headers.
3.  Prevent public access to the backend application port.
4.  Configure the application and embedded server to trust only the
    intended proxy infrastructure.

Forwarded headers are not trustworthy simply because they have an
`X-Forwarded-` prefix.

## 10. Common Mistakes

  -----------------------------------------------------------------------
  Mistake                 Consequence             Correction
  ----------------------- ----------------------- -----------------------
  Missing                 Application may         Set the header and
  `X-Forwarded-Proto`     generate HTTP URLs      enable forwarded-header
                                                  processing

  Publicly exposed        Clients can bypass the  Restrict backend
  backend port            proxy                   network access

  Missing original Host   Backend may see an      Forward the intended
  header                  incorrect hostname      Host header

  Incorrect timeout       Requests may wait too   Configure suitable
  settings                long or fail            connect, read, client
                          unexpectedly            and server timeouts

  No health checks        New requests may reach  Configure suitable
                          failed instances        health checks

  Expired certificate     HTTPS outage            Automate renewal and
                                                  monitor expiry

  No upstream keepalive   Extra connection        Configure connection
                          overhead                reuse where appropriate

  Trusting all forwarded  Client information can  Trust only known
  headers                 be spoofed              proxies

  One proxy instance only Single point of failure Use redundant proxy
                                                  instances and a highly
                                                  available entry point

  Ignoring internal       Sensitive traffic may   Use re-encryption or
  encryption              be exposed              mTLS when required
  -----------------------------------------------------------------------

## 11. Interview Questions

### Basic questions

**1. What is a proxy?**

A proxy is an intermediate server that receives a request from one
system and forwards it to another system.

**2. What is the difference between a forward proxy and a reverse
proxy?**

A forward proxy represents the client and controls outgoing traffic. A
reverse proxy represents the server and manages incoming traffic.

**3. What is the main purpose of a reverse proxy?**

It provides load balancing, routing, TLS termination, caching, security
controls and centralised traffic management.

**4. Can Nginx work as a load balancer?**

Yes. Nginx can distribute incoming requests across multiple backend
servers using algorithms such as round robin and least connections.

### Intermediate questions

**5. What is the CONNECT method?**

CONNECT asks a forward proxy to establish a TCP tunnel to a destination,
commonly for HTTPS traffic.

**6. What is TLS termination?**

The proxy handles the client-facing TLS connection, decrypts the request
and forwards it to the backend.

**7. What is the difference between TLS termination and passthrough?**

With termination, the proxy decrypts the traffic. With passthrough, it
forwards the encrypted connection without decrypting it.

**8. What is TLS re-encryption?**

The proxy terminates the client's TLS connection and establishes a
separate TLS connection to the backend.

**9. What is SNI?**

SNI allows the client to specify the hostname during the TLS handshake
so the server can select the correct certificate.

**10. What is the difference between active and passive health checks?**

Active checks independently probe the backend. Passive checks observe
actual traffic and detect failures from request outcomes.

### Advanced and scenario-based questions

**11. Why does Spring Boot generate HTTP redirect URLs even though users
access HTTPS?**

TLS may terminate at the reverse proxy, while Spring Boot receives HTTP.
Configure forwarded headers and enable suitable Spring Boot
forwarded-header processing.

**12. Why should backend ports not be publicly accessible?**

Clients could bypass proxy security controls and potentially send forged
forwarded headers directly to the application.

**13. How does Nginx handle many connections efficiently?**

It uses an event-driven architecture and non-blocking I/O, allowing a
small number of worker processes to manage many connections.

**14. When would you choose HAProxy over Nginx?**

When advanced load balancing, active health checking, TCP proxying and
detailed connection management are central requirements.

**15. Can HAProxy work with databases?**

Yes. HAProxy can proxy TCP connections to database endpoints, but
database topology and protocol-specific requirements must be considered.

**16. What happens if the reverse proxy goes down?**

If there is only one proxy, clients may lose access even when the
backend applications are healthy. Redundant proxies and a highly
available entry point help avoid this single point of failure.

**17. How do you prevent spoofing of X-Forwarded-For?**

Restrict backend access to trusted proxies, configure the proxy to
overwrite untrusted headers and configure the application to trust only
known proxies.

**18. How can certificates be renewed without causing downtime?**

Automate renewal, validate the updated configuration and perform a
graceful proxy reload.

## 12. Revision Checklist

Use this checklist to revise the topic before an interview.

-   [ ] A proxy is an intermediate server between systems.
-   [ ] Forward proxy represents the client.
-   [ ] Reverse proxy represents the server.
-   [ ] Forward proxy controls outgoing traffic.
-   [ ] Reverse proxy manages incoming traffic.
-   [ ] HTTPS through a forward proxy commonly uses CONNECT tunnelling.
-   [ ] A reverse proxy can provide load balancing and routing.
-   [ ] Nginx uses an event-driven architecture.
-   [ ] Nginx serves static files and supports reverse proxying.
-   [ ] HAProxy supports Layer 4 and Layer 7 proxying.
-   [ ] HAProxy supports active health checks in its open-source
    version.
-   [ ] Nginx uses `upstream`, `proxy_pass` and `proxy_set_header`.
-   [ ] HAProxy uses `global`, `defaults`, `frontend` and `backend`.
-   [ ] TLS termination decrypts client traffic at the proxy.
-   [ ] TLS passthrough forwards encrypted traffic without decryption.
-   [ ] TLS re-encryption creates a separate TLS connection to the
    backend.
-   [ ] SNI helps select the correct certificate for a hostname.
-   [ ] Spring Boot can process forwarded headers.
-   [ ] Only trusted proxies should provide trusted forwarded headers.
-   [ ] Certificates need automated renewal and expiry monitoring.

## 13. Practical Spring Boot Architecture

Consider an application with three Spring Boot services:

-   Account Service
-   Payment Service
-   Customer Service

Expose all services through one public domain using Nginx.

![Spring Boot proxy architecture](../../images/spring-boot-proxy-architecture.png)

Example public URLs:

  Public URL                    Backend
  ----------------------------- ------------------
  `api.example.com/accounts`    Account Service
  `api.example.com/payments`    Payment Service
  `api.example.com/customers`   Customer Service

### Example request flow

The user calls:

``` http
GET https://api.example.com/accounts/123
```

The flow is:

1.  Browser establishes HTTPS with Nginx.
2.  Nginx completes the TLS handshake.
3.  Nginx decrypts the request.
4.  Nginx identifies the `/accounts` path.
5.  Nginx forwards the request to Account Service.
6.  Account Service processes the request.
7.  Account Service returns the response to Nginx.
8.  Nginx sends the response to the browser over HTTPS.

### Important points for a Spring Boot developer

-   Your application may receive HTTP even when the public URL uses
    HTTPS.
-   Your application may see the proxy's IP instead of the original
    client IP.
-   Configure forwarded-header processing correctly.
-   Do not expose backend ports publicly.
-   Align proxy, application and client timeouts.
-   Use suitable health checks and load balancing when running multiple
    instances.

------------------------------------------------------------------------

## Recommended Study Sequence

  Session   Topic                What you should be able to explain
  --------- -------------------- ------------------------------------------------
  1         Proxy fundamentals   What a proxy is and why it is used
  2         Forward proxy        Outgoing traffic, CONNECT and TLS interception
  3         Reverse proxy        Request routing and load balancing
  4         Nginx                Worker architecture and configuration
  5         HAProxy              Frontend, backend, ACL and health checks
  6         Nginx vs HAProxy     When to select each
  7         TLS                  Termination, passthrough and re-encryption
  8         Spring Boot          Forwarded headers and proxy trust
  9         Revision             Common mistakes and interview questions

**Final learning recommendation:** Focus especially on reverse proxy
request flow, Nginx configuration, TLS termination and Spring Boot
forwarded headers. These topics connect networking concepts directly to
day-to-day backend development and production troubleshooting.
