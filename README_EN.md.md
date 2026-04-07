# Bypassing the Iranian Firewall During a Total Blackout

> Research into the architecture of censorship circumvention under complete internet shutdown conditions. Based on analysis of real working configurations and practical experiments.

---

## Table of Contents

- [Context: What is the Iranian Blackout](#context)
- [Analysis of Working Configurations](#analysis-of-working-configurations)
- [How It Actually Works](#how-it-actually-works)
- [Solution Architecture](#solution-architecture)
- [Step-by-Step Guide](#step-by-step-guide)
- [ArvanCloud: Observations and Research](#arvancloud-observations-and-research)
- [What Didn't Work](#what-didnt-work)
- [Current Status and Open Questions](#current-status-and-open-questions)

---

## Context

Under normal conditions, the Iranian firewall blocks individual websites and services. However, during wartime, authorities imposed a **total blackout** — the country was switched into a national intranet mode. International traffic is completely severed; only resources within the Iranian network remain accessible.

The blackout has been ongoing for several months. Under these conditions, standard VPNs and proxies fail — their IPs are blocked, and any connection to the outside world is cut at the DPI (Deep Packet Inspection) level.

---

## Analysis of Working Configurations

Two VLESS configs that were functional during the blackout served as a starting point:

```
vless://0a1176af-bdc9-4cd8-b7cb-ec139e9be5db@s2.vahshat.xyz:80?type=ws&security=none&path=%2Fws&host=v.greentab.ir#1571

vless://b808b985-4c1c-4c4c-85dc-15c118ce48e3@s2.vahshat.xyz:80?type=ws&security=none&path=%2Fws&host=v.greentab.ir#1521
```

### Parameter Breakdown

| Parameter | Value | Meaning |
|---|---|---|
| Protocol | VLESS | Lightweight proxy protocol |
| Server | `s2.vahshat.xyz` | Real backend |
| Port | `80` | Standard HTTP — no TLS |
| Transport | WebSocket | WS over HTTP |
| Security | `none` | No TLS — intentional |
| Path | `/ws` | WS endpoint |
| Host | `v.greentab.ir` | **Key parameter** |

### DNS Trace

Resolving `s2.vahshat.xyz` via Google DNS:

```json
{
  "Answer": [
    {"name": "s2.vahshat.xyz", "type": 5, "data": "v.greentab.ir."},
    {"name": "v.greentab.ir", "type": 1, "data": "185.143.233.235"},
    {"name": "v.greentab.ir", "type": 1, "data": "185.143.234.235"}
  ]
}
```

`s2.vahshat.xyz` is a CNAME pointing to `v.greentab.ir`. Both domains belong to the same owner. The `greentab.ir` domain is a real Iranian service (heavily advertised on social media), hosted on ArvanCloud. The config author uses their own site's domain as the Host header value.

---

## How It Actually Works

Initially, it was assumed the scheme relied on proxying through the ArvanCloud CDN. This turned out to be an **incorrect conclusion**.

**The actual mechanism is Host header spoofing:**

```
TCP connection → directly to the server IP (s2.vahshat.xyz / your VPS)
HTTP header    → Host: v.greentab.ir
```

ArvanCloud is **not part of the chain** here. It is simply the hosting provider for `greentab.ir`. The domain is used solely as the Host header value.

**Why this works during a blackout:**

DPI inspects HTTP headers and sees:
```
TCP :80  (plain HTTP — no TLS, no suspicious port)
Host: v.greentab.ir  ← Iranian .ir domain
Upgrade: websocket
```

An Iranian `.ir` domain in the Host header lowers the inspection priority. DPI passes the connection through. Traffic flows directly to the external VPS.

**Why no TLS:**  
With TLS, the Host header is hidden inside SNI, and DPI can block based on SNI. Without TLS, the Host is visible in plaintext — which is exactly what the scheme exploits.

---

## Solution Architecture

```
[Client in Iran]
       │
       │ TCP:80, WebSocket
       │ HTTP Host: v.greentab.ir  ← .ir domain in the header
       │
       │ (DPI sees an Iranian domain → passes through)
       │
       ▼
[External VPS]  ← Xray-core, VLESS+WS, port 80
  Example: Aeza, Stockholm, AS210644
       │
       ▼
[Internet]
```

### Final Config Format

```
vless://[UUID]@[VPS IP or domain]:80?type=ws&security=none&path=%2Fws&host=v.greentab.ir#name
```

The key part — `host=v.greentab.ir` stays unchanged regardless of which VPS you use.

---

## Step-by-Step Guide

### 1. Choosing a VPS

You need a provider with a **clean AS** — major datacenters (Hetzner, DigitalOcean, Vultr) are widely blocked in Iran.

| Provider | AS | Location | Price | Payment |
|---|---|---|---|---|
| Aeza.net | AS210644 | Finland/Sweden | ~€2/mo | USDT, XMR, BTC |
| Frantech/BuyVM | AS53667 | Luxembourg | ~$2/mo | Crypto |
| Pq.hosting | AS9123 | Moldova/NL | ~€2/mo | Crypto |

**Minimum spec:** 1 vCPU, 512MB RAM, Ubuntu 24.04

**Check the IP before buying:** ask a contact inside Iran to open `https://check-host.net/check-http?host=http://[IP]` and verify from Iranian nodes.

### 2. Installing Xray

```bash
apt update && apt upgrade -y
bash -c "$(curl -L https://github.com/XTLS/Xray-install/raw/main/install-release.sh)" @ install
xray uuid  # save the UUID
ufw allow 80/tcp && ufw allow 22/tcp && ufw enable
```

### 3. Xray Configuration

`/usr/local/etc/xray/config.json`:

```json
{
  "log": { "loglevel": "warning" },
  "inbounds": [
    {
      "port": 80,
      "protocol": "vless",
      "settings": {
        "clients": [{ "id": "YOUR-UUID" }],
        "decryption": "none"
      },
      "streamSettings": {
        "network": "ws",
        "security": "none",
        "wsSettings": {
          "path": "/ws"
        }
      }
    }
  ],
  "outbounds": [{ "protocol": "freedom" }]
}
```

```bash
systemctl restart xray && systemctl enable xray && systemctl status xray
```

### 4. Final Client Config

```
vless://YOUR-UUID@YOUR_VPS_IP:80?type=ws&security=none&path=%2Fws&host=v.greentab.ir#myserver
```

Import into: v2rayNG (Android), Streisand / FoXray (iOS), v2rayN / Nekoray (Windows)

---

## ArvanCloud: Observations and Research

During the research, ArvanCloud was explored as a potential CDN front. Although this strategy proved unworkable, the observations are independently interesting.

### What is ArvanCloud

**Official name:** Navyan Abr Arvan Private Limited Company  
**Founded:** 2015  
**Founders:** Pouya Pirhoseinloo (CEO) and Farhad Fatemi  
**Market share:** ~49% of Iran's cloud market

Hosts critical Iranian infrastructure: the website of the President of Iran, the state news agency IRNA, the Ministry of Islamic Culture. Senior managers are current or former employees of Iran's Ministry of Intelligence (MOIS).

### Sanctions

| Date | Regulator | Reason |
|---|---|---|
| November 2022 | EU | Participation in censorship and internet blackouts |
| June 2023 | US (Treasury/OFAC) | Key partner in developing the national intranet |
| 2023 | UK | Human rights violations |
| 2024 | EU lifted sanctions | Following declaration of termination of government contracts |

### Notable Observations

**Panel access:**
- `arvancloud.ir` — original site, returns 503 for users outside Iran
- `panel.arvancloud.ru` — Russian mirror, accessible **only via mobile network** (LTE/3G). Unavailable over Wi-Fi — confirming the mirror operates through Iranian mobile infrastructure, not the global internet

**Registration verification:**
- On `panel.arvancloud.ru`, confirmation codes are sent **only to Iranian numbers (+98)**
- Russian numbers receive no code despite the Russian domain
- On the original `arvancloud.ir`, new account registration is completely blocked

**Why CDN fronting through ArvanCloud doesn't work:**  
According to a contact inside Iran, new domains added to ArvanCloud CDN receive IPs from the private range `10.x.x.x` instead of public Anycast IPs (`185.143.x.x`). This makes CDN fronting via ArvanCloud unavailable to new users.

### The ArvanCloud Paradox

The company builds the censorship infrastructure while theoretically being an ideal bypass channel — the regime cannot block its own infrastructure. In practice, however, ArvanCloud is deliberately inaccessible to external users in precisely the ways that would make it useful.

---

## What Didn't Work

### CDN Fronting via ArvanCloud

The strategy proved flawed. New domains receive private IPs, panel access requires an Iranian mobile connection, and original site registration is closed.

### ParsPack CDN

Iranian CDN ParsPack (`my.parspack.com`) stated directly:

> *"Due to restrictions caused by severe filtering of CDN IPs, it is not possible to enable proxy mode for new CDNs"*

### Direct Connection Without Host Spoofing

VLESS+WS to an external IP without the correct Host header — cut by DPI immediately.

---

## Current Status and Open Questions

### Results

Direct connection via VPS in Stockholm (Aeza, AS210644) with `host=v.greentab.ir` produced Uplink and Downlink — the scheme was confirmed as working. DPI presumably detected the traffic pattern after some time and added the IP to a dynamic blocklist.

### Open Questions

- Is being added to the blocklist temporary? How long does it last?
- Which other Iranian `.ir` domains work as a Host header during a blackout?
- Is there a way to slow down DPI detection — port rotation, browser traffic emulation?
- Would frequent VPS IP rotation help against a dynamic blocklist?

### The Only Reliable Test

Verification through a contact inside Iran under real blackout conditions.

---

## Useful Resources

- [net4people/bbs](https://github.com/net4people/bbs) — censorship circumvention discussion
- [bootmortis/iran-hosted-domains](https://github.com/bootmortis/iran-hosted-domains) — list of Iranian domains and blocked ASNs
- [XTLS/Xray-core](https://github.com/XTLS/Xray-core) — Xray core
- [ipinfo.io](https://ipinfo.io) — AS and IP owner lookup
- [check-host.net](https://check-host.net) — availability check from multiple countries
- Telegram channels with working configs: `@BINNER_IRAN`, `@v2rayng_config`, `@configfa`

---

## Disclaimer

This repository was created purely for research purposes to document internet censorship circumvention methods. The information is intended to help people access the open internet under conditions of state-imposed restrictions.
