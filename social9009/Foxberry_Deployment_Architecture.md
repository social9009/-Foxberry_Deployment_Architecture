<div align="center">

<img src="https://img.shields.io/badge/PRODUCTION-READY-brightgreen?style=for-the-badge&logo=checkmarx&logoColor=white" />
<img src="https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white" />
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
<img src="https://img.shields.io/badge/GoDaddy-1BDBDB?style=for-the-badge&logo=godaddy&logoColor=white" />
<img src="https://img.shields.io/badge/SSL%2FTLS-FF6B35?style=for-the-badge&logo=letsencrypt&logoColor=white" />
<img src="https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white" />

# 🏗️ Production Deployment Architecture

### GoDaddy Domain + SSL  →  Nginx (Frontend + Reverse Proxy)  →  Docker (Backend API)

> **Complete guide** covering DNS setup, SSL certificate installation, Nginx configuration,  
> Docker deployment, reverse proxy, traffic flow, and SSL renewal for real-world production.

---

[![DNS](https://img.shields.io/badge/Phase_1-GoDaddy_DNS-1BDBDB?style=flat-square&logo=godaddy)](.)
[![SSL](https://img.shields.io/badge/Phase_2-SSL_Certificate-FF6B35?style=flat-square&logo=openssl)](.)
[![Nginx](https://img.shields.io/badge/Phase_3-Nginx_Frontend-009639?style=flat-square&logo=nginx)](.)
[![Proxy](https://img.shields.io/badge/Phase_4-Reverse_Proxy-0066CC?style=flat-square&logo=nginx)](.)
[![Docker](https://img.shields.io/badge/Phase_5-Docker_Backend-2496ED?style=flat-square&logo=docker)](.)
[![Renew](https://img.shields.io/badge/Phase_6-SSL_Renewal-FF4444?style=flat-square&logo=letsencrypt)](.)

</div>

---

## 📑 Table of Contents

| # | Section | Description |
|---|---------|-------------|
| 1 | [🌐 Overall Architecture](#-overall-architecture--traffic-flow) | Full system overview & traffic flow |
| 2 | [🗺️ GoDaddy DNS Setup](#%EF%B8%8F-phase-1-godaddy-domain--dns-setup) | Domain purchase, DNS records, propagation |
| 3 | [🔒 SSL Certificate](#-phase-2-godaddy-ssl-certificate) | CSR generation, installation, validation |
| 4 | [⚙️ Nginx Installation](#%EF%B8%8F-phase-3-nginx-installation--global-config) | Install, global nginx.conf, performance tuning |
| 5 | [🖥️ Frontend Server Block](#%EF%B8%8F-phase-4-nginx-frontend-server-block) | SSL block, SPA routing, caching, security headers |
| 6 | [🔀 Reverse Proxy](#-phase-5-nginx-reverse-proxy--traffic-to-docker) | Proxy config, headers, WebSocket, rate limiting |
| 7 | [🐳 Docker Backend](#-phase-6-docker-backend-deployment) | Dockerfile, docker-compose, networking |
| 8 | [🔁 SSL Renewal](#-phase-7-ssl-certificate-renewal) | Renewal process, Nginx changes, automation |
| 9 | [📊 Key Parameters](#-phase-8-critical-parameters-reference) | All critical config values explained |
| 10 | [🛠️ Troubleshooting](#%EF%B8%8F-phase-9-troubleshooting--monitoring) | 502, SSL errors, latency, validation |

---

## 🌐 Overall Architecture & Traffic Flow

### 🔷 High-Level System Diagram

```
╔══════════════════════════════════════════════════════════════════════════════════╗
║                        PRODUCTION ARCHITECTURE OVERVIEW                         ║
╚══════════════════════════════════════════════════════════════════════════════════╝

  ┌─────────────────────────────────────────────────────────────────────────────┐
  │                           INTERNET / CLIENT SIDE                            │
  │                                                                             │
  │   👤 User Browser          🌍 GoDaddy DNS              🖥️  Server (VPS)    │
  │   yourdomain.com    ──►   A Record Lookup      ──►    Public IP            │
  │   Port: 443 (HTTPS)        TTL: 600s                   203.0.113.10         │
  └─────────────────────────────────────────────────────────────────────────────┘
                                      │
                          ┌───────────▼───────────┐
                          │     UFW FIREWALL       │
                          │  ✅ 22  ✅ 80  ✅ 443  │
                          └───────────┬───────────┘
                                      │
                 ╔════════════════════▼═════════════════════╗
                 ║              NGINX SERVER                 ║
                 ║           (SSL Termination)               ║
                 ║                                           ║
                 ║  Port 80 ──► 301 Redirect ──► Port 443   ║
                 ║                                           ║
                 ║  Port 443 (HTTPS / HTTP2)                 ║
                 ║  ┌─────────────────────────────────────┐ ║
                 ║  │  GoDaddy SSL Certificate             │ ║
                 ║  │  yourdomain_combined.crt             │ ║
                 ║  │  yourdomain.key                      │ ║
                 ║  │  TLS 1.2 / TLS 1.3 only             │ ║
                 ║  └─────────────────────────────────────┘ ║
                 ║                                           ║
                 ║  Request Router (location blocks):        ║
                 ║  ┌──────────────┬──────────────────────┐ ║
                 ║  │  /           │  /api/*               │ ║
                 ║  │  Static Files│  Reverse Proxy        │ ║
                 ║  │  /var/www/app│  proxy_pass           │ ║
                 ║  └──────┬───────┴──────────┬───────────┘ ║
                 ╚═════════╪══════════════════╪═════════════╝
                           │                  │
             ┌─────────────▼───┐    ┌─────────▼──────────────────┐
             │  Frontend Files │    │   Docker Internal Network   │
             │  /var/www/app   │    │   172.17.0.0/16             │
             │  index.html     │    │                             │
             │  main.js        │    │  ┌──────────────────────┐   │
             │  styles.css     │    │  │  Backend Container   │   │
             │  assets/        │    │  │  127.0.0.1:3000      │   │
             └─────────────────┘    │  │  Node/Python/Java    │   │
                                    │  └──────────┬───────────┘   │
                                    │             │               │
                                    │  ┌──────────▼───────────┐   │
                                    │  │  PostgreSQL Container│   │
                                    │  │  Redis Container     │   │
                                    │  └──────────────────────┘   │
                                    └────────────────────────────-─┘
```

---

### 🔷 Detailed Request Lifecycle (Step-by-Step)

```mermaid
sequenceDiagram
    autonumber
    actor User as 👤 User Browser
    participant DNS as 🌍 GoDaddy DNS
    participant FW as 🛡️ UFW Firewall
    participant NX80 as ⚙️ Nginx :80
    participant NX443 as 🔒 Nginx :443 (SSL)
    participant FS as 📁 Static Files
    participant RP as 🔀 Reverse Proxy
    participant BK as 🐳 Docker Backend
    participant DB as 🗄️ PostgreSQL

    User->>DNS: DNS Lookup yourdomain.com
    DNS-->>User: A Record → 203.0.113.10

    User->>FW: TCP SYN to :443
    FW-->>User: Port allowed ✅

    User->>NX443: TLS ClientHello
    NX443-->>User: GoDaddy Certificate + TLS 1.3 handshake
    Note over User,NX443: 🔐 Encrypted tunnel established

    alt HTTP request (port 80)
        User->>NX80: GET http://yourdomain.com/
        NX80-->>User: 301 Redirect → https://yourdomain.com/
    end

    User->>NX443: GET /  (Frontend request)
    NX443->>FS: serve /var/www/app/index.html
    FS-->>NX443: HTML + JS + CSS
    NX443-->>User: 200 OK (compressed, cached headers)

    User->>NX443: POST /api/users  (API request)
    NX443->>RP: Route to upstream backend_api
    RP->>BK: HTTP POST http://127.0.0.1:3000/api/users
    Note over RP,BK: X-Real-IP, X-Forwarded-For, X-Forwarded-Proto added
    BK->>DB: SELECT / INSERT query
    DB-->>BK: Result rows
    BK-->>RP: 200 JSON response
    RP-->>NX443: Proxy response
    NX443-->>User: 200 OK (JSON, encrypted)
```

---

### 🔷 Port Flow & Network Topology

```
  ┌─────────────────────────────────────────────────────────────────────┐
  │                         PORT FLOW DIAGRAM                           │
  └─────────────────────────────────────────────────────────────────────┘

  INTERNET                  SERVER (203.0.113.10)            DOCKER NETWORK
  ─────────                 ──────────────────────           ──────────────
                            UFW RULES
  User :random ──HTTPS──►  :443  ──► Nginx SSL Block
                                         │
  User :random ──HTTP───►  :80   ──► 301 Redirect ──► :443

                            NGINX (processes)
                                         │
                                         ├── /            ──► /var/www/app (disk)
                                         │
                                         └── /api/*       ──► proxy_pass
                                                                   │
                                                    127.0.0.1:3000 (host loopback)
                                                                   │
                                                         ┌─────────▼──────────┐
                                                         │  DOCKER CONTAINER  │
                                                         │  backend_api:3000  │
                                                         │  (172.17.0.2:3000) │
                                                         └─────────┬──────────┘
                                                                   │  app-network
                                                         ┌─────────▼──────────┐
                                                         │  postgres_db:5432   │
                                                         │  redis_cache:6379   │
                                                         └────────────────────┘

  ⚠️  CRITICAL: Docker port binding must be "127.0.0.1:3000:3000"
      NOT "3000:3000" — prevents direct internet exposure!
```

---

### 🔷 Architecture Component Map

```mermaid
graph TB
    subgraph INTERNET ["🌐 Internet"]
        USER["👤 User Browser\nHTTPS :443"]
        GODNS["🌍 GoDaddy DNS\nA Record → Server IP"]
    end

    subgraph SERVER ["🖥️ Production Server (Ubuntu 24.04)"]
        subgraph FIREWALL ["🛡️ UFW Firewall"]
            FW["Port 22 ✅ SSH\nPort 80 ✅ HTTP\nPort 443 ✅ HTTPS"]
        end

        subgraph NGINX_LAYER ["⚙️ Nginx Layer"]
            N80["Nginx :80\nHTTP → HTTPS\n301 Redirect"]
            N443["Nginx :443\nSSL Termination\nHTTP/2\nGzip\nRate Limiting"]
            SSL["🔒 GoDaddy SSL\nTLS 1.2 / 1.3\nyourdomain_combined.crt\nyourdomain.key"]
            STATIC["📁 Static Files\n/var/www/app\nReact/Vue Build\nCache: 1 year"]
            PROXY["🔀 Reverse Proxy\nproxy_pass\nupstream backend_api\nkeepalive: 32"]
        end

        subgraph DOCKER_LAYER ["🐳 Docker Layer"]
            NET["🔗 Docker Network\napp-network\n172.17.0.0/16"]
            API["📦 backend_api\nNode/Python/Go\n127.0.0.1:3000\nHEALTHCHECK"]
            PG["🗄️ postgres_db\nPostgreSQL 16\nVolume: pg_data"]
            RD["⚡ redis_cache\nRedis 7\nVolume: redis_data"]
        end
    end

    USER -->|"DNS Query"| GODNS
    GODNS -->|"A Record: 203.0.113.10"| FIREWALL
    FW -->|"Port 80"| N80
    FW -->|"Port 443"| N443
    N80 -->|"301 Redirect"| N443
    N443 --- SSL
    N443 -->|"/ requests"| STATIC
    N443 -->|"/api/* requests"| PROXY
    PROXY -->|"HTTP proxy_pass\n127.0.0.1:3000"| NET
    NET --> API
    API --> PG
    API --> RD

    style INTERNET fill:#1a2040,color:#7dd3fc,stroke:#3b82f6
    style SERVER fill:#1a2a1a,color:#86efac,stroke:#22c55e
    style FIREWALL fill:#2a1a1a,color:#fca5a5,stroke:#ef4444
    style NGINX_LAYER fill:#1a2a1f,color:#6ee7b7,stroke:#10b981
    style DOCKER_LAYER fill:#1a1f2a,color:#93c5fd,stroke:#3b82f6
```

---

## 🗺️ Phase 1: GoDaddy Domain & DNS Setup

<div align="center">

![GoDaddy](https://img.shields.io/badge/GoDaddy-Dashboard-1BDBDB?style=for-the-badge&logo=godaddy&logoColor=black)
![DNS](https://img.shields.io/badge/DNS-A_Record-FF6B35?style=for-the-badge&logo=cloudflare&logoColor=white)
![TTL](https://img.shields.io/badge/TTL-600s-9B59B6?style=for-the-badge)

</div>

### 1.1 GoDaddy DNS Records

After purchasing the domain, navigate to:
> **GoDaddy Dashboard → My Products → DNS → Manage DNS**

```
╔══════════════════════════════════════════════════════════════════╗
║                    GODADDY DNS CONFIGURATION                     ║
╠════════╦══════════════╦══════════════════════╦══════════════════╣
║ TYPE   ║ HOST         ║ VALUE                ║ TTL              ║
╠════════╬══════════════╬══════════════════════╬══════════════════╣
║ A      ║ @            ║ 203.0.113.10         ║ 600 seconds      ║
║ A      ║ www          ║ 203.0.113.10         ║ 600 seconds      ║
║ CNAME  ║ api          ║ @                    ║ 600 seconds      ║
╚════════╩══════════════╩══════════════════════╩══════════════════╝
  
  @ = yourdomain.com (apex domain)
  www = www.yourdomain.com
  api = api.yourdomain.com (optional subdomain)
```

> 💡 **Why TTL 600?** Shorter TTL = DNS changes propagate in ~10 minutes. After stable deployment, you can increase to 3600 or 86400 for performance.

### 1.2 Verify DNS Propagation

```bash
# ── Check DNS resolution ──────────────────────────────────────────
$ nslookup yourdomain.com 8.8.8.8
Server:         8.8.8.8
Address:        8.8.8.8#53

Non-authoritative answer:
Name:   yourdomain.com
Address: 203.0.113.10                        ← ✅ Your server IP

# ── Using dig ────────────────────────────────────────────────────
$ dig yourdomain.com +short
203.0.113.10                                 ← ✅ Expected

# ── Check propagation globally ───────────────────────────────────
$ host yourdomain.com 1.1.1.1               # Cloudflare DNS
yourdomain.com has address 203.0.113.10      ← ✅ Propagated
```

### 1.3 Server Firewall Setup (UFW)

```bash
# ── Step 1: SSH FIRST (critical — do this before anything else!) ──
$ sudo ufw allow 22/tcp
Rules updated

# ── Step 2: Allow web ports ───────────────────────────────────────
$ sudo ufw allow 80/tcp
$ sudo ufw allow 443/tcp

# ── Step 3: Enable firewall ───────────────────────────────────────
$ sudo ufw enable
Command may disrupt existing ssh connections. Proceed with operation (y|n)? y
Firewall is active and enabled on system startup

# ── Verify ───────────────────────────────────────────────────────
$ sudo ufw status verbose
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)

To                         Action      From
──                         ──────      ────
22/tcp                     ALLOW IN    Anywhere    ← ✅ SSH
80/tcp                     ALLOW IN    Anywhere    ← ✅ HTTP
443/tcp                    ALLOW IN    Anywhere    ← ✅ HTTPS
```

---

## 🔒 Phase 2: GoDaddy SSL Certificate

<div align="center">

![OpenSSL](https://img.shields.io/badge/OpenSSL-CSR_Generation-721412?style=for-the-badge&logo=openssl&logoColor=white)
![TLS](https://img.shields.io/badge/TLS-1.2%20%2F%201.3-00897B?style=for-the-badge)
![Validity](https://img.shields.io/badge/Validity-1--2_Years-E65100?style=for-the-badge)

</div>

### 2.1 SSL Certificate Types

| Type | Domain Coverage | Validation | Best For |
|------|----------------|------------|----------|
| **Standard DV** | `yourdomain.com` + `www` | Email / DNS | Single site |
| **Wildcard DV** | `*.yourdomain.com` | Email / DNS | Multiple subdomains |
| **OV SSL** | Single / Multi | Organization docs | Business |
| **EV SSL** | Single / Multi | Full verification | Enterprise |

### 2.2 Generate CSR on Server

```bash
# ── Create SSL directory ──────────────────────────────────────────
$ sudo mkdir -p /etc/ssl/godaddy
$ cd /etc/ssl/godaddy

# ── Generate 2048-bit RSA private key ────────────────────────────
$ sudo openssl genrsa -out yourdomain.key 2048
Generating RSA private key, 2048 bit long modulus
........................................................................+++++
.....................................+++++
e is 65537 (0x010001)

# ── Generate CSR ─────────────────────────────────────────────────
$ sudo openssl req -new -key yourdomain.key \
    -out yourdomain.csr \
    -subj "/C=IN/ST=Maharashtra/L=Mumbai/O=YourCompany/CN=yourdomain.com"

# ── Display CSR to copy to GoDaddy ───────────────────────────────
$ sudo cat yourdomain.csr
-----BEGIN CERTIFICATE REQUEST-----
MIICpDCCAYwCAQAwYzELMAkGA1UEBhMCSU4xEzARBgNVBAgMCk1haGFy
YXNodHJhMQ8wDQYDVQQHDAZNdW1iYWkxFjAUBgNVBAoMDVlvdXJDb21w
YW55MRYwFAYDVQQDDA15b3VyZG9tYWluLmNvbTCC...
-----END CERTIFICATE REQUEST-----
```

### 2.3 Validation Flow

```mermaid
flowchart LR
    A["📋 Submit CSR\nto GoDaddy"] --> B{Validation\nMethod}
    B -->|Email| C["📧 Email to\nadmin@yourdomain.com\n~5 minutes"]
    B -->|DNS| D["📝 Add TXT Record\n_gdtoken.yourdomain.com\n~10 minutes"]
    C --> E["✅ Domain\nValidated"]
    D --> E
    E --> F["📦 Download\nyourdomain.crt\ngd_bundle-g2-g1.crt"]
    F --> G["🔗 Combine\nCerts on Server"]
    G --> H["⚙️ Configure\nNginx SSL"]

    style A fill:#1e3a5f,color:#90caf9,stroke:#42a5f5
    style E fill:#1b5e20,color:#a5d6a7,stroke:#66bb6a
    style H fill:#4a1942,color:#ce93d8,stroke:#ab47bc
```

### 2.4 Install Certificate on Server

```bash
# ── Upload cert files from local machine ─────────────────────────
$ scp yourdomain.crt      user@203.0.113.10:/tmp/
$ scp gd_bundle-g2-g1.crt user@203.0.113.10:/tmp/

# ── On server: combine cert + chain (ORDER IS CRITICAL!) ─────────
#   ✅ CORRECT:  your cert FIRST, then the bundle
#   ❌ WRONG:    bundle first causes errors on older clients
$ sudo cat /tmp/yourdomain.crt /tmp/gd_bundle-g2-g1.crt \
    > /etc/ssl/godaddy/yourdomain_combined.crt

# ── Secure permissions ────────────────────────────────────────────
$ sudo chmod 600 /etc/ssl/godaddy/yourdomain.key          # Private key: owner only
$ sudo chmod 644 /etc/ssl/godaddy/yourdomain_combined.crt # Cert: world readable
$ sudo chown root:root /etc/ssl/godaddy/*

# ── Verify certificate details ────────────────────────────────────
$ sudo openssl x509 -in /etc/ssl/godaddy/yourdomain_combined.crt \
    -noout -subject -issuer -dates

subject=CN = yourdomain.com
issuer=C = US, O = Go Daddy CA, CN = Go Daddy Secure Certificate Authority
notBefore=Jan  1 00:00:00 2025 GMT
notAfter=Jan  1 00:00:00 2026 GMT               ← ✅ Note this date!

# ── KEY MATCH VERIFICATION (modulus must be identical) ───────────
$ openssl x509 -noout -modulus -in yourdomain_combined.crt | md5sum
a3f2c1d4e5b6789012345678abcdef01  -              ← Must match ↓

$ openssl rsa -noout -modulus -in yourdomain.key | md5sum
a3f2c1d4e5b6789012345678abcdef01  -              ← ✅ Match confirmed!
```

---

## ⚙️ Phase 3: Nginx Installation & Global Config

<div align="center">

![Nginx](https://img.shields.io/badge/Nginx-1.24+-009639?style=for-the-badge&logo=nginx&logoColor=white)
![Workers](https://img.shields.io/badge/workers-auto_(CPU_cores)-00ACC1?style=for-the-badge)
![Connections](https://img.shields.io/badge/connections-4096_per_worker-6A1B9A?style=for-the-badge)

</div>

### 3.1 Install Nginx

```bash
$ sudo apt update && sudo apt install nginx -y

# ── Start and enable ──────────────────────────────────────────────
$ sudo systemctl start nginx
$ sudo systemctl enable nginx

Created symlink /etc/lib/systemd/system/multi-user.target.wants/nginx.service

# ── Check status ─────────────────────────────────────────────────
$ sudo systemctl status nginx
● nginx.service - A high performance web server
   Loaded: loaded (/lib/systemd/system/nginx.service; enabled)
   Active: ● active (running) since Mon 2025-01-01 10:00:00 UTC

# ── Deploy frontend build ─────────────────────────────────────────
$ sudo mkdir -p /var/www/app
$ sudo chown -R $USER:www-data /var/www/app
$ cp -r ./dist/* /var/www/app/         # Vite/Vue
# OR: cp -r ./build/* /var/www/app/   # CRA React
```

### 3.2 `/etc/nginx/nginx.conf` — Global Performance Config

```nginx
# ════════════════════════════════════════════════════════════════
#  /etc/nginx/nginx.conf  ─  PRODUCTION CONFIGURATION
# ════════════════════════════════════════════════════════════════

user  www-data;
worker_processes  auto;              # Matches CPU core count automatically
worker_rlimit_nofile  65535;         # Max open files per worker (increase ulimit too)
pid   /run/nginx.pid;

events {
    worker_connections  4096;        # Max simultaneous connections per worker
                                     # Total capacity = worker_processes × 4096
    multi_accept  on;                # Accept all pending connections at once
    use  epoll;                      # Linux epoll: most efficient event model
}

http {
    # ── MIME Types ──────────────────────────────────────────────
    include       /etc/nginx/mime.types;
    default_type  application/octet-stream;

    # ── Performance: Zero-copy & Buffering ──────────────────────
    sendfile            on;          # Kernel-level file transfer (critical for static)
    tcp_nopush          on;          # Bundle response headers into single packet
    tcp_nodelay         on;          # Disable Nagle — send small packets immediately
    keepalive_timeout   65;          # Keep TCP connection open for 65 seconds
    keepalive_requests  100;         # Max requests per keep-alive connection

    # ── Gzip Compression ────────────────────────────────────────
    gzip              on;
    gzip_vary         on;            # Add Vary: Accept-Encoding header
    gzip_proxied      any;           # Compress proxied responses too
    gzip_comp_level   6;             # 1-9: Level 6 = best speed/ratio balance
    gzip_min_length   1000;          # Only compress responses > 1KB
    gzip_types
        text/plain text/css text/xml
        application/json application/javascript
        application/xml+rss application/atom+xml
        image/svg+xml font/woff2;

    # ── Buffer Sizes ─────────────────────────────────────────────
    client_body_buffer_size      128k;   # Buffer for request body
    client_max_body_size         50m;    # Max upload size (adjust per app)
    client_header_buffer_size    1k;
    large_client_header_buffers  4 16k;

    # ── Timeouts ─────────────────────────────────────────────────
    client_body_timeout    30s;     # Time for client to send request body
    client_header_timeout  30s;     # Time for client to send headers
    send_timeout           30s;     # Time between packets to client

    # ── Security ─────────────────────────────────────────────────
    server_tokens  off;              # Hide nginx version from headers & error pages
    server_names_hash_bucket_size  64;

    # ── Logging Format ───────────────────────────────────────────
    log_format  main  '$remote_addr - $remote_user [$time_local] '
                      '"$request" $status $body_bytes_sent '
                      '"$http_referer" "$http_user_agent" '
                      'rt=$request_time uct=$upstream_connect_time '
                      'uht=$upstream_header_time urt=$upstream_response_time';

    access_log  /var/log/nginx/access.log  main;
    error_log   /var/log/nginx/error.log   warn;

    # ── Rate Limiting Zones (DDoS Protection) ────────────────────
    limit_req_zone   $binary_remote_addr  zone=api_zone:10m   rate=30r/s;
    limit_req_zone   $binary_remote_addr  zone=login_zone:10m rate=5r/s;
    limit_conn_zone  $binary_remote_addr  zone=conn_zone:10m;

    include /etc/nginx/conf.d/*.conf;
    include /etc/nginx/sites-enabled/*;
}
```

---

## 🖥️ Phase 4: Nginx Frontend Server Block

<div align="center">

![HTTPS](https://img.shields.io/badge/HTTPS-HTTP%2F2-2196F3?style=for-the-badge&logo=lets-encrypt&logoColor=white)
![SPA](https://img.shields.io/badge/SPA-React%20%2F%20Vue%20%2F%20Angular-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Cache](https://img.shields.io/badge/Cache-1_Year_Assets-4CAF50?style=for-the-badge)

</div>

### `/etc/nginx/sites-available/yourdomain.com`

```nginx
# ════════════════════════════════════════════════════════════════
#  BLOCK 1: HTTP → HTTPS Redirect (port 80)
# ════════════════════════════════════════════════════════════════
server {
    listen      80;
    listen      [::]:80;
    server_name yourdomain.com www.yourdomain.com;

    # Redirect ALL HTTP traffic to HTTPS permanently (301)
    return 301 https://$host$request_uri;
}

# ════════════════════════════════════════════════════════════════
#  BLOCK 2: HTTPS Main Server (port 443)
# ════════════════════════════════════════════════════════════════
server {
    listen      443 ssl http2;          # Enable HTTP/2 for multiplexing
    listen      [::]:443 ssl http2;
    server_name yourdomain.com www.yourdomain.com;
    root        /var/www/app;
    index       index.html;

    # ── GoDaddy SSL Certificate ──────────────────────────────────
    ssl_certificate      /etc/ssl/godaddy/yourdomain_combined.crt;
    ssl_certificate_key  /etc/ssl/godaddy/yourdomain.key;

    # ── TLS Protocol Configuration ───────────────────────────────
    ssl_protocols              TLSv1.2 TLSv1.3;   # Disable SSLv3, TLS 1.0, 1.1
    ssl_prefer_server_ciphers  on;
    ssl_ciphers                'ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256
                                :ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384
                                :ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305
                                :DHE-RSA-AES128-GCM-SHA256';

    # ── SSL Session Cache (resume sessions = faster handshakes) ──
    ssl_session_cache    shared:SSL:50m;   # 50MB shared across all workers
    ssl_session_timeout  1d;               # Session valid for 1 day
    ssl_session_tickets  off;             # Disable tickets (PFS compliance)

    # ── OCSP Stapling (reduces cert validation latency) ──────────
    ssl_stapling         on;
    ssl_stapling_verify  on;
    resolver             8.8.8.8 1.1.1.1 valid=300s;
    resolver_timeout     5s;

    # ── Diffie-Hellman Parameters (Perfect Forward Secrecy) ──────
    # Generate once: sudo openssl dhparam -out /etc/nginx/dhparam.pem 2048
    ssl_dhparam  /etc/nginx/dhparam.pem;

    # ── HTTP Security Headers ────────────────────────────────────
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;
    add_header X-Frame-Options           "SAMEORIGIN"                                   always;
    add_header X-Content-Type-Options    "nosniff"                                      always;
    add_header X-XSS-Protection          "1; mode=block"                                always;
    add_header Referrer-Policy           "strict-origin-when-cross-origin"              always;
    add_header Permissions-Policy        "camera=(), microphone=(), geolocation=()"     always;
    add_header Content-Security-Policy   "default-src 'self'; script-src 'self' 'unsafe-inline'" always;

    # ── SPA Frontend Routing (React/Vue/Angular) ─────────────────
    location / {
        try_files $uri $uri/ /index.html;  # Fallback to index.html for client-side routing
        expires 1h;                         # Cache HTML for 1 hour
        add_header Cache-Control "public, must-revalidate";
    }

    # ── Long-lived Cache for Hashed Static Assets ────────────────
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2|ttf|eot|webp)$ {
        expires           1y;
        add_header        Cache-Control "public, immutable";
        access_log        off;      # Don't log every asset hit
        log_not_found     off;
        etag              on;
    }

    # ── Health Check Endpoint ─────────────────────────────────────
    location = /health {
        access_log  off;
        return 200  '{"status":"ok","server":"nginx"}';
        add_header  Content-Type application/json;
    }

    # ── Block Sensitive Files ─────────────────────────────────────
    location ~* \.(htaccess|htpasswd|\.git|\.env|\.sql|\.bak|\.log)$ {
        deny all;
        return 404;
    }

    # ── Block common scan/exploit paths ──────────────────────────
    location ~* /(wp-admin|wp-login|phpmyadmin|adminer|\.well-known/acme-challenge) {
        deny all;
        return 404;
    }
}
```

### Enable Site

```bash
# ── Generate DH params (one-time setup, ~2 minutes) ──────────────
$ sudo openssl dhparam -out /etc/nginx/dhparam.pem 2048
Generating DH parameters, 2048 bit long safe prime, generator 2
..............................................++*++*

# ── Enable site by creating symlink ──────────────────────────────
$ sudo ln -s /etc/nginx/sites-available/yourdomain.com \
             /etc/nginx/sites-enabled/

# ── Remove default site ───────────────────────────────────────────
$ sudo rm -f /etc/nginx/sites-enabled/default

# ── TEST BEFORE RELOAD (critical habit!) ─────────────────────────
$ sudo nginx -t
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful  ← ✅

# ── Zero-downtime reload ──────────────────────────────────────────
$ sudo systemctl reload nginx   # reload (graceful) NOT restart
```

---

## 🔀 Phase 5: Nginx Reverse Proxy → Traffic to Docker

<div align="center">

![Proxy](https://img.shields.io/badge/Reverse_Proxy-SSL_Terminated-0066CC?style=for-the-badge&logo=nginx&logoColor=white)
![Upstream](https://img.shields.io/badge/Upstream-keepalive_32-E91E63?style=for-the-badge)
![Headers](https://img.shields.io/badge/Headers-X--Real--IP_XFF-FF9800?style=for-the-badge)

</div>

### 5.1 Proxy Traffic Flow

```
  CLIENT                    NGINX                     DOCKER BACKEND
  ──────                    ─────                     ──────────────
  
  HTTPS POST                                          HTTP POST
  /api/users    ──────►   [SSL Terminated]  ──────►  /api/users
  Port 443                 Port 443 (in)              Port 3000
  Encrypted                                           Plaintext (internal)
  
                           Headers ADDED by Nginx:
                           ┌─────────────────────────────────────┐
                           │ Host:              yourdomain.com    │
                           │ X-Real-IP:         45.23.10.5        │  ← real client IP
                           │ X-Forwarded-For:   45.23.10.5        │  ← proxy chain
                           │ X-Forwarded-Proto: https             │  ← original scheme
                           │ X-Forwarded-Host:  yourdomain.com    │
                           └─────────────────────────────────────┘
```

### 5.2 Upstream + Proxy Configuration

```nginx
# ════════════════════════════════════════════════════════════════
#  Add ABOVE the server{} blocks (inside http{} context)
# ════════════════════════════════════════════════════════════════

upstream backend_api {
    server  127.0.0.1:3000;          # Docker backend on localhost

    # ── Keep connections alive to backend (big performance win) ──
    keepalive          32;            # Maintain 32 idle connections
    keepalive_requests 100;           # Requests per connection before close
    keepalive_timeout  60s;           # Keep idle connection for 60 seconds

    # ── Load balancing options (uncomment for multi-instance) ────
    # least_conn;                     # Route to least busy backend
    # ip_hash;                        # Sticky sessions by client IP

    # ── Multiple backend instances example ───────────────────────
    # server  127.0.0.1:3001;
    # server  127.0.0.1:3002;
}

# ════════════════════════════════════════════════════════════════
#  Inside the server{} block (port 443)
# ════════════════════════════════════════════════════════════════

# ── API Reverse Proxy with Rate Limiting ─────────────────────────
location /api/ {

    # ── Rate Limiting ───────────────────────────────────────────
    limit_req   zone=api_zone burst=50 nodelay;  # 30r/s sustained, burst 50
    limit_conn  conn_zone 50;                     # Max 50 concurrent from one IP

    # ── Core Proxy Directive ────────────────────────────────────
    proxy_pass         http://backend_api;        # Forward to upstream block

    # ── HTTP Version (REQUIRED for keepalive to upstream) ───────
    proxy_http_version 1.1;

    # ── WebSocket / Connection upgrade support ──────────────────
    proxy_set_header   Upgrade    $http_upgrade;
    proxy_set_header   Connection "upgrade";

    # ── Forward real client information ─────────────────────────
    proxy_set_header   Host               $host;
    proxy_set_header   X-Real-IP          $remote_addr;
    proxy_set_header   X-Forwarded-For    $proxy_add_x_forwarded_for;
    proxy_set_header   X-Forwarded-Proto  $scheme;   # Tells backend: "was HTTPS"
    proxy_set_header   X-Forwarded-Host   $host;
    proxy_set_header   X-Request-ID       $request_id;

    # ── Buffer Configuration ─────────────────────────────────────
    proxy_buffering           on;
    proxy_buffer_size         128k;    # Buffer for response headers
    proxy_buffers             4 256k;  # Buffers for response body
    proxy_busy_buffers_size   256k;    # Max buffers in use at once
    proxy_temp_file_write_size 256k;

    # ── Timeout Configuration ────────────────────────────────────
    proxy_connect_timeout  30s;        # Time to connect to backend
    proxy_send_timeout     60s;        # Time to send request to backend
    proxy_read_timeout     60s;        # Time to wait for backend response
                                        # Increase for long-running operations

    # ── Error Recovery ───────────────────────────────────────────
    proxy_next_upstream         error timeout http_502 http_503 http_504;
    proxy_next_upstream_tries   2;      # Try next upstream server on failure
    proxy_next_upstream_timeout 0;      # No limit on retry time

    # ── Hide backend server info ─────────────────────────────────
    proxy_hide_header  X-Powered-By;
    proxy_hide_header  Server;
}

# ── WebSocket endpoint (Socket.io, real-time features) ───────────
location /ws/ {
    proxy_pass          http://backend_api;
    proxy_http_version  1.1;
    proxy_set_header    Upgrade    $http_upgrade;
    proxy_set_header    Connection "Upgrade";
    proxy_set_header    Host       $host;
    proxy_set_header    X-Real-IP  $remote_addr;
    proxy_read_timeout  86400s;     # 24 hours for persistent WebSocket connections
    proxy_send_timeout  86400s;
}
```

### 5.3 Why Each Header Matters

| Header | What It Does | Missing = Problem |
|--------|-------------|-------------------|
| `X-Real-IP` | Real client IP | Backend logs show Nginx IP (127.0.0.1) instead of user IP |
| `X-Forwarded-For` | Full proxy chain | Rate limiting by IP breaks; security audits fail |
| `X-Forwarded-Proto: https` | Original scheme was HTTPS | Backend generates `http://` redirect URLs → infinite redirect loop |
| `Host` | Original domain name | Virtual hosting breaks; cookie domain mismatch |
| `proxy_http_version 1.1` | Enables HTTP keepalive | New TCP connection for every request → high latency under load |
| `Connection: upgrade` | WebSocket passthrough | WebSocket connections get rejected with 400 |

---

## 🐳 Phase 6: Docker Backend Deployment

<div align="center">

![Docker](https://img.shields.io/badge/Docker-Multi--Stage_Build-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Compose](https://img.shields.io/badge/Docker_Compose-3.9-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Security](https://img.shields.io/badge/Security-Non--root_User-E53935?style=for-the-badge&logo=docker&logoColor=white)

</div>

### 6.1 Docker Network Architecture

```
  ┌────────────────────────────────────────────────────────────────┐
  │                    DOCKER NETWORK TOPOLOGY                     │
  │                    app-network (bridge)                        │
  │                    Subnet: 172.20.0.0/16                       │
  │                                                                │
  │  ┌──────────────────┐     ┌───────────────────────────────┐   │
  │  │  backend_api     │────►│  postgres_db                  │   │
  │  │  172.20.0.2:3000 │     │  172.20.0.3:5432              │   │
  │  │  Exposed on:     │     │  NOT exposed to host          │   │
  │  │  127.0.0.1:3000  │     └───────────────────────────────┘   │
  │  │  (localhost only)│                                          │
  │  └──────────────────┘     ┌───────────────────────────────┐   │
  │          ▲                │  redis_cache                  │   │
  │          │                │  172.20.0.4:6379              │   │
  │     ─────┘                │  NOT exposed to host          │   │
  │  Nginx proxy_pass         └───────────────────────────────┘   │
  │  http://127.0.0.1:3000                                         │
  └────────────────────────────────────────────────────────────────┘

  ⚠️  postgres_db and redis_cache have NO port bindings to host
     They are ONLY accessible within the Docker app-network
```

### 6.2 Dockerfile (Multi-Stage Production Build)

```dockerfile
# ════════════════════════════════════════════════════════════════
#  Dockerfile — Production Multi-Stage Build
# ════════════════════════════════════════════════════════════════

# ── Stage 1: Build ───────────────────────────────────────────────
FROM node:20-alpine AS builder
LABEL stage="builder"

WORKDIR /app

# Copy package files first (layer cache optimization)
COPY package*.json ./
RUN npm ci --only=production && npm cache clean --force

COPY . .
RUN npm run build

# ── Stage 2: Production ──────────────────────────────────────────
FROM node:20-alpine AS production
LABEL maintainer="your-team@company.com"
LABEL version="1.0.0"

WORKDIR /app

# Create non-root user (security best practice)
RUN addgroup -S appgroup && adduser -S appuser -G appgroup

# Copy only what's needed from builder stage
COPY --from=builder --chown=appuser:appgroup /app/node_modules ./node_modules
COPY --from=builder --chown=appuser:appgroup /app/dist        ./dist
COPY --chown=appuser:appgroup package.json .

# Switch to non-root user
USER appuser

# Document which port the app uses
EXPOSE 3000

# Health check — Docker marks container (un)healthy based on this
HEALTHCHECK \
    --interval=30s \    # Check every 30 seconds
    --timeout=5s   \    # Fail if no response in 5 seconds
    --start-period=15s \# Grace period after start
    --retries=3         # Mark unhealthy after 3 consecutive failures
    CMD wget --no-verbose --tries=1 --spider http://localhost:3000/health \
        || exit 1

CMD ["node", "dist/server.js"]
```

### 6.3 `docker-compose.yml` — Full Production Stack

```yaml
# ════════════════════════════════════════════════════════════════
#  docker-compose.yml  ─  Production Stack
# ════════════════════════════════════════════════════════════════
version: '3.9'

services:

  # ── Backend API ────────────────────────────────────────────────
  backend_api:
    build:
      context:    ./backend
      dockerfile: Dockerfile
      target:     production
    container_name: backend_api
    image:          myapp/backend:latest
    restart:        unless-stopped          # Auto-restart on crash or reboot

    ports:
      - "127.0.0.1:3000:3000"              # ✅ Localhost only (NOT 0.0.0.0:3000!)

    environment:
      NODE_ENV:   production
      PORT:       3000
      DB_HOST:    postgres_db              # Container name as hostname
      DB_PORT:    5432
      DB_NAME:    appdb
      REDIS_HOST: redis_cache
      REDIS_PORT: 6379

    env_file:
      - .env.production                    # Secrets: DB passwords, JWT secret, etc.

    networks:
      - app-network

    depends_on:
      postgres_db:
        condition: service_healthy         # Wait for DB health check to pass
      redis_cache:
        condition: service_healthy

    logging:
      driver: "json-file"
      options:
        max-size: "100m"                   # Rotate logs at 100MB
        max-file: "3"                      # Keep 3 rotated files

    deploy:
      resources:
        limits:
          cpus:   '1.0'                    # Max 1 CPU core
          memory: 512M                     # Max 512MB RAM
        reservations:
          memory: 256M                     # Guaranteed 256MB

    healthcheck:
      test:         ["CMD", "wget", "--spider", "-q", "http://localhost:3000/health"]
      interval:     30s
      timeout:      5s
      start_period: 15s
      retries:      3

  # ── PostgreSQL Database ────────────────────────────────────────
  postgres_db:
    image:          postgres:16-alpine
    container_name: postgres_db
    restart:        unless-stopped

    environment:
      POSTGRES_DB:            appdb
      POSTGRES_USER:          appuser
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password

    secrets:
      - db_password

    volumes:
      - postgres_data:/var/lib/postgresql/data    # Persistent storage
      - ./init.sql:/docker-entrypoint-initdb.d/   # Init scripts

    networks:
      - app-network

    # NO ports: section — not exposed to host network!

    healthcheck:
      test:     ["CMD-SHELL", "pg_isready -U appuser -d appdb"]
      interval: 10s
      timeout:  5s
      retries:  5

    logging:
      driver: "json-file"
      options:
        max-size: "50m"
        max-file: "3"

  # ── Redis Cache ────────────────────────────────────────────────
  redis_cache:
    image:          redis:7-alpine
    container_name: redis_cache
    restart:        unless-stopped

    command: >
      redis-server
      --requirepass ${REDIS_PASSWORD}
      --maxmemory 256mb
      --maxmemory-policy allkeys-lru
      --save 900 1
      --save 300 10

    volumes:
      - redis_data:/data

    networks:
      - app-network

    # NO ports: section — internal only!

    healthcheck:
      test:     ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout:  3s
      retries:  3

# ── Networks ───────────────────────────────────────────────────────
networks:
  app-network:
    driver: bridge
    ipam:
      config:
        - subnet: 172.20.0.0/16

# ── Volumes (persistent data) ──────────────────────────────────────
volumes:
  postgres_data:
    driver: local
  redis_data:
    driver: local

# ── Secrets ────────────────────────────────────────────────────────
secrets:
  db_password:
    file: ./secrets/db_password.txt        # Never commit this file!
```

### 6.4 Deploy Commands

```bash
# ── Build and start in background ───────────────────────────────
$ docker compose up -d --build
[+] Building 45.2s (15/15) FINISHED
[+] Running 3/3
 ✔ Container postgres_db   Started   0.8s
 ✔ Container redis_cache   Started   0.6s
 ✔ Container backend_api   Started   1.2s

# ── Verify all containers are healthy ───────────────────────────
$ docker compose ps
NAME            IMAGE              COMMAND       SERVICE       STATUS
backend_api     myapp/backend:1    "node dist…"  backend_api   Up 2h (healthy)   ← ✅
postgres_db     postgres:16        "docker-ent…" postgres_db   Up 2h (healthy)   ← ✅
redis_cache     redis:7            "docker-ent…" redis_cache   Up 2h (healthy)   ← ✅

# ── Test backend is reachable from host ──────────────────────────
$ curl -s http://127.0.0.1:3000/health | python3 -m json.tool
{
    "status": "ok",
    "uptime": 7200,
    "version": "1.0.0",
    "database": "connected",
    "redis": "connected"
}

# ── Watch live logs ──────────────────────────────────────────────
$ docker compose logs -f backend_api

# ── Monitor resource usage ───────────────────────────────────────
$ docker stats --no-stream
CONTAINER      CPU %   MEM USAGE / LIMIT   MEM %   NET I/O         BLOCK I/O
backend_api    1.2%    118MiB / 512MiB     23.0%   12.4MB / 8.2MB  1.2GB / 450MB  ← ✅
postgres_db    0.3%    45MiB / 1GiB         4.4%   8.1MB / 5.6MB   500MB / 200MB
redis_cache    0.1%    8MiB / 256MiB         3.1%   2.1MB / 1.8MB   10MB / 5MB
```

---

## 🔁 Phase 7: SSL Certificate Renewal

<div align="center">

![Expiry](https://img.shields.io/badge/Cert_Expiry-1--2_Years-E53935?style=for-the-badge&logo=letsencrypt&logoColor=white)
![Alert](https://img.shields.io/badge/Alert_At-30_Days_Before-FF9800?style=for-the-badge)
![Downtime](https://img.shields.io/badge/Renewal_Downtime-Zero-4CAF50?style=for-the-badge)

</div>

### 7.1 Check Current Certificate Expiry

```bash
# ── Check expiry from file ───────────────────────────────────────
$ sudo openssl x509 -in /etc/ssl/godaddy/yourdomain_combined.crt \
    -noout -enddate
notAfter=Jan  1 00:00:00 2026 GMT                 ← Note this date!

# ── Check expiry from live server ────────────────────────────────
$ echo | openssl s_client \
    -connect yourdomain.com:443 \
    -servername yourdomain.com 2>/dev/null \
    | openssl x509 -noout -dates

notBefore=Jan  1 00:00:00 2025 GMT
notAfter=Jan  1 00:00:00 2026 GMT                 ← 365 days

# ── Days remaining ───────────────────────────────────────────────
$ echo | openssl s_client -connect yourdomain.com:443 2>/dev/null \
    | openssl x509 -noout -enddate \
    | awk -F= '{print $2}' \
    | xargs -I{} date -d "{}" +%s \
    | xargs -I{} bash -c 'echo "Days left: $(( ({} - $(date +%s)) / 86400 ))"'
Days left: 287
```

### 7.2 Renewal Process

```mermaid
flowchart TD
    A["⏰ 30 Days Before Expiry\nSet Calendar Reminder"] --> B["Generate New CSR\n(reuse existing .key)"]
    B --> C["Submit CSR to GoDaddy\nDashboard → Re-key"]
    C --> D["Domain Validation\n(Email or DNS TXT)"]
    D --> E["Download New Cert Bundle\nyourdomain_new.crt\ngd_bundle-g2-g1.crt"]
    E --> F["Combine on Server\ncat new.crt + bundle"]
    F --> G{"nginx -t\nConfig Test"}
    G -->|"✅ Syntax OK"| H["nginx reload\nZero Downtime"]
    G -->|"❌ Error"| I["Fix Config\nCheck cert paths"]
    I --> G
    H --> J["Verify Live\nopenssl s_client"]
    J --> K["✅ Done!\nNew cert active"]

    style A fill:#4a1942,color:#ce93d8,stroke:#ab47bc
    style K fill:#1b5e20,color:#a5d6a7,stroke:#66bb6a
    style G fill:#1a237e,color:#9fa8da,stroke:#5c6bc0
    style I fill:#b71c1c,color:#ef9a9a,stroke:#e53935
```

### 7.3 Renewal Commands

```bash
# ── Step 1: Generate renewal CSR (keeping same private key) ──────
$ sudo openssl req -new \
    -key /etc/ssl/godaddy/yourdomain.key \
    -out /etc/ssl/godaddy/yourdomain_renewal.csr \
    -subj "/C=IN/ST=Maharashtra/L=Mumbai/O=YourCompany/CN=yourdomain.com"

# ── Step 2: Copy CSR content and submit to GoDaddy ───────────────
$ sudo cat /etc/ssl/godaddy/yourdomain_renewal.csr

# ── Step 3: After GoDaddy issues new cert — install it ───────────
$ sudo cat /tmp/yourdomain_new.crt /tmp/gd_bundle-g2-g1.crt \
    > /etc/ssl/godaddy/yourdomain_combined.crt

# ── Step 4: Test Nginx config (NO downtime if this fails) ────────
$ sudo nginx -t
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful  ← ✅

# ── Step 5: Graceful reload (zero-downtime) ──────────────────────
$ sudo systemctl reload nginx
#   reload = finish active requests then reload config
#   restart = kill all connections NOW (avoid in production!)

# ── Step 6: Verify new cert is live ──────────────────────────────
$ echo | openssl s_client -connect yourdomain.com:443 2>/dev/null \
    | openssl x509 -noout -dates
notAfter=Jan  1 00:00:00 2027 GMT   ← ✅ New expiry!
```

### 7.4 Nginx Config Changes During Renewal

| Directive | Change Needed? | When |
|-----------|---------------|------|
| `ssl_certificate` | Only if filename changed | Update path → reload |
| `ssl_certificate_key` | Only if new key generated | Update path → reload |
| `ssl_protocols` | Rarely | Only if GoDaddy changes min TLS |
| `ssl_ciphers` | Rarely | Only for security compliance updates |
| `ssl_stapling` | No | Chain is embedded in combined.crt |

### 7.5 Automated Expiry Monitor (Cron)

```bash
#!/bin/bash
# /usr/local/bin/check_ssl_expiry.sh

DOMAIN="yourdomain.com"
ALERT_DAYS=30
EMAIL="admin@yourdomain.com"

# Get expiry date from live server
EXPIRY=$(echo | openssl s_client \
    -connect $DOMAIN:443 \
    -servername $DOMAIN 2>/dev/null \
    | openssl x509 -noout -enddate \
    | cut -d= -f2)

EXPIRY_EPOCH=$(date -d "$EXPIRY" +%s)
TODAY_EPOCH=$(date +%s)
DAYS_LEFT=$(( ($EXPIRY_EPOCH - $TODAY_EPOCH) / 86400 ))

echo "[$(date)] SSL cert for $DOMAIN expires in $DAYS_LEFT days ($EXPIRY)"

if [ "$DAYS_LEFT" -lt "$ALERT_DAYS" ]; then
    echo "⚠️ ALERT: SSL cert expires in $DAYS_LEFT days! Renew immediately!" \
    | mail -s "🔴 SSL Expiry Alert: $DOMAIN ($DAYS_LEFT days left)" $EMAIL
    logger -t ssl_check "ALERT: $DOMAIN SSL expires in $DAYS_LEFT days"
fi
```

```bash
# ── Make executable and add to crontab ───────────────────────────
$ sudo chmod +x /usr/local/bin/check_ssl_expiry.sh

# ── Add to root crontab (runs daily at 9 AM) ─────────────────────
$ sudo crontab -e
0 9 * * * /usr/local/bin/check_ssl_expiry.sh >> /var/log/ssl_check.log 2>&1
```

---

## 📊 Phase 8: Critical Parameters Reference

### Nginx: Global Performance Parameters

| Parameter | Production Value | Why It Matters | Impact If Wrong |
|-----------|----------------|----------------|-----------------|
| `worker_processes` | `auto` | Matches CPU cores | Under-utilization or context switching |
| `worker_connections` | `4096` | Max connections/worker | Total = workers × connections |
| `worker_rlimit_nofile` | `65535` | Max open file handles | "Too many open files" errors |
| `use epoll` | `epoll` | Efficient Linux event model | Higher CPU usage on load |
| `sendfile on` | `on` | Zero-copy file transfer | 2× slower static file serving |
| `tcp_nopush on` | `on` | Bundle headers in one packet | Extra TCP round trip |
| `gzip_comp_level` | `6` | CPU vs compression ratio | Too high = CPU spike |
| `client_max_body_size` | `50m` | Max upload size | 413 errors on large uploads |
| `keepalive_timeout` | `65` | TCP connection reuse time | New TCP handshake per request |

### Nginx: SSL/TLS Parameters

| Parameter | Value | Security Impact |
|-----------|-------|----------------|
| `ssl_protocols` | `TLSv1.2 TLSv1.3` | Blocks downgrade attacks |
| `ssl_session_cache` | `shared:SSL:50m` | Faster TLS resume |
| `ssl_stapling on` | `on` | Eliminates OCSP round-trip |
| `ssl_dhparam` | 2048-bit | Enables Perfect Forward Secrecy |
| `HSTS max-age` | `31536000` (1 year) | Forces HTTPS in browsers |

### Nginx: Reverse Proxy Parameters

| Parameter | Value | Why Critical |
|-----------|-------|-------------|
| `proxy_http_version` | `1.1` | Enables keepalive to backend |
| `keepalive` | `32` | Persistent backend connections |
| `proxy_connect_timeout` | `30s` | Backend startup tolerance |
| `proxy_read_timeout` | `60s` | Long API operations |
| `proxy_buffering` | `on` | Protects slow clients |
| `proxy_next_upstream` | `error timeout 502 503` | Fail-over resilience |
| `limit_req burst` | `50` | Absorbs traffic spikes |

### Docker: Security & Performance Parameters

| Parameter | Value | Why It Matters |
|-----------|-------|---------------|
| `ports` | `"127.0.0.1:3000:3000"` | Prevents internet exposure |
| `restart` | `unless-stopped` | Survives server reboots |
| `USER` | `appuser` (non-root) | Container breakout prevention |
| `memory limit` | `512M` | Prevents host OOM |
| `HEALTHCHECK` | `/health` endpoint | Orchestrator-aware health state |
| `max-size logs` | `100m` | Prevents disk fill |
| `network` | Custom bridge | Isolated container comms |

---

## 🛠️ Phase 9: Troubleshooting & Monitoring

### 9.1 Problem → Diagnosis Flow

```mermaid
flowchart TD
    P["🔴 Problem Reported"] --> Q1{What error\ndo users see?}

    Q1 -->|"502 Bad Gateway"| R1["Check backend\ndocker compose ps\ncurl 127.0.0.1:3000/health"]
    Q1 -->|"SSL Error"| R2["Verify cert\nopenssl verify\nCheck expiry date"]
    Q1 -->|"404 Not Found"| R3["Check try_files\nnginx -t\nls /var/www/app"]
    Q1 -->|"Slow Response"| R4["Check logs\nawk slow requests\ndocker stats"]
    Q1 -->|"Site Unreachable"| R5["Check DNS\nping server IP\nufw status"]

    R1 --> S1{"Container\nhealthy?"}
    S1 -->|No| T1["docker compose restart backend_api\ndocker compose logs -f backend_api"]
    S1 -->|Yes| T2["Check nginx error log\ntail -f /var/log/nginx/error.log"]

    R2 --> S2{"Cert\nexpired?"}
    S2 -->|Yes| T3["Emergency renewal\nfollow Phase 7"]
    S2 -->|No| T4["Check key-cert match\nmodulus md5sum comparison"]

    style P fill:#b71c1c,color:#ef9a9a,stroke:#e53935
    style T3 fill:#e65100,color:#ffcc80,stroke:#ff9800
    style T1 fill:#1b5e20,color:#a5d6a7,stroke:#66bb6a
```

### 9.2 Debug Commands Reference

```bash
# ════════════════════════════════════════════════════════════════
#  🔴 502 BAD GATEWAY — Debug Steps
# ════════════════════════════════════════════════════════════════

# 1. Check container status
$ docker compose ps
# Expected: STATUS = "Up X hours (healthy)"

# 2. Test backend directly
$ curl -sv http://127.0.0.1:3000/health
# Expected: HTTP/1.1 200 OK

# 3. Check nginx error log
$ sudo tail -50 /var/log/nginx/error.log | grep "502\|upstream\|connect"

# 4. Check backend logs
$ docker compose logs --tail=100 backend_api

# 5. Verify nginx upstream config
$ sudo nginx -T | grep -A5 "upstream"

# ════════════════════════════════════════════════════════════════
#  🟡 PERFORMANCE — Monitoring Commands
# ════════════════════════════════════════════════════════════════

# Requests taking > 1 second
$ awk '$NF > 1 {print $0}' /var/log/nginx/access.log | tail -20

# Top 10 slowest requests today
$ awk '{print $NF, $7}' /var/log/nginx/access.log \
    | sort -rn | head -10

# Request rate per minute
$ awk '{print substr($4, 2, 17)}' /var/log/nginx/access.log \
    | sort | uniq -c | tail -30

# Real-time monitoring
$ sudo tail -f /var/log/nginx/access.log | \
    awk '{print $1, $7, $9, $NF"s"}'

# Docker resource usage
$ docker stats backend_api --format \
    "table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}\t{{.NetIO}}"

# ════════════════════════════════════════════════════════════════
#  ✅ FULL STACK HEALTH VALIDATION
# ════════════════════════════════════════════════════════════════

# Step 1: DNS resolution
$ dig yourdomain.com +short
203.0.113.10                                     ← ✅ Correct IP

# Step 2: HTTP → HTTPS redirect
$ curl -sI http://yourdomain.com | head -3
HTTP/1.1 301 Moved Permanently                   ← ✅ Redirect
Location: https://yourdomain.com/

# Step 3: HTTPS + security headers
$ curl -sI https://yourdomain.com | grep -iE 'http|strict|x-frame|content-type'
HTTP/2 200                                        ← ✅ HTTPS working
strict-transport-security: max-age=31536000       ← ✅ HSTS
x-frame-options: SAMEORIGIN                       ← ✅ Clickjacking protection
x-content-type-options: nosniff                   ← ✅ MIME sniffing blocked

# Step 4: API proxy
$ curl -s https://yourdomain.com/api/health | python3 -m json.tool
{
    "status": "ok",
    "uptime": 86400,
    "database": "connected"
}                                                  ← ✅ Backend responding

# Step 5: Certificate info
$ curl -vI https://yourdomain.com 2>&1 | grep -E 'subject|issuer|expire'
*  subject: CN=yourdomain.com
*  issuer: CN=Go Daddy Secure Certificate Authority
*  expire date: Jan  1 00:00:00 2027 GMT           ← ✅ Not expired
```

### 9.3 Production Deployment Checklist

```
╔══════════════════════════════════════════════════════════════╗
║                PRODUCTION DEPLOYMENT CHECKLIST               ║
╠══════════════════════════════════════════════════════════════╣
║  DNS & Network                                               ║
║  ☐ A record pointing to correct static IP                   ║
║  ☐ www subdomain configured                                 ║
║  ☐ DNS propagated (dig +short confirms IP)                  ║
║  ☐ UFW: only 22, 80, 443 open                               ║
╠══════════════════════════════════════════════════════════════╣
║  SSL Certificate                                             ║
║  ☐ Certificate installed and combined correctly             ║
║  ☐ Private key matches certificate (md5sum)                 ║
║  ☐ Expiry date noted, reminder set at -30 days              ║
║  ☐ SSL Labs score: A+ (https://ssllabs.com/ssltest)         ║
╠══════════════════════════════════════════════════════════════╣
║  Nginx Configuration                                         ║
║  ☐ nginx -t passes with no errors                           ║
║  ☐ HTTP → HTTPS redirect: 301                               ║
║  ☐ HTTP/2 enabled (listen 443 ssl http2)                    ║
║  ☐ Gzip compression active                                  ║
║  ☐ Security headers present                                 ║
║  ☐ Rate limiting configured                                 ║
║  ☐ Static asset caching: 1 year immutable                   ║
║  ☐ SPA routing: try_files $uri $uri/ /index.html            ║
╠══════════════════════════════════════════════════════════════╣
║  Reverse Proxy                                               ║
║  ☐ proxy_pass to 127.0.0.1:3000                             ║
║  ☐ X-Real-IP header forwarded                               ║
║  ☐ X-Forwarded-Proto: https forwarded                       ║
║  ☐ proxy_http_version 1.1 set                               ║
║  ☐ Keepalive connections to backend                         ║
╠══════════════════════════════════════════════════════════════╣
║  Docker Backend                                              ║
║  ☐ Ports bound to 127.0.0.1 (NOT 0.0.0.0)                  ║
║  ☐ All containers status: healthy                           ║
║  ☐ Running as non-root user                                 ║
║  ☐ Memory limits set                                        ║
║  ☐ restart: unless-stopped                                  ║
║  ☐ Log rotation configured                                  ║
║  ☐ .env secrets NOT in git                                  ║
╠══════════════════════════════════════════════════════════════╣
║  Monitoring                                                  ║
║  ☐ SSL expiry cron job active                               ║
║  ☐ Error log monitoring set up                              ║
║  ☐ docker stats / resource limits verified                  ║
╚══════════════════════════════════════════════════════════════╝
```

---

<div align="center">

## 🎯 Quick Reference Card

| Layer | Location | Reload Command |
|-------|----------|---------------|
| Nginx config | `/etc/nginx/sites-available/` | `sudo nginx -t && sudo systemctl reload nginx` |
| Frontend files | `/var/www/app/` | No reload needed |
| SSL certificate | `/etc/ssl/godaddy/` | Replace file → `nginx reload` |
| Backend code | Docker container | `docker compose up -d --build backend_api` |
| Backend env vars | `.env.production` | `docker compose up -d` (restarts container) |
| Docker compose | `docker-compose.yml` | `docker compose up -d` |

---

**Built with** ❤️ **for production reliability**

![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu_24.04-E95420?style=flat-square&logo=ubuntu&logoColor=white)
![SSL](https://img.shields.io/badge/SSL-A%2B_Grade-brightgreen?style=flat-square)

</div>
