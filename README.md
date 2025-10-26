# UniFi Site-to-Site VPN with Policy-Based Routing for Streaming Media Players

## Overview

These instructions document how to configure a route-based IPsec Site-to-Site VPN between two Ubiquiti UniFi locations, enabling bidirectional LAN-to-LAN communication.  Policy-based routing enables selected devices (e.g., Streaming Media Players) to egress through a remote site's WAN.

- Site **Alpha** - primary site
- Site **Beta** - secondary site

DuckDNS.org is used for dynamic DNS at both sites.

---

## Network Architecture

### Site Details

| Site   | LAN Subnet       | WAN IP          | DDNS FQDN                  | Tunnel IP       |
|--------|------------------|-----------------|----------------------------|-----------------|
| Alpha  | 192.168.10.0/24  | 1.2.3.4         | alpha.duckdns.org          | 192.168.230.1   |
| Beta   | 192.168.20.0/24  | 5.6.7.8         | beta.duckdns.org           | 192.168.230.2   |

### Traffic Flow Summary

| Source                           | Destination          | Path                                      |
|----------------------------------|----------------------|-------------------------------------------|
| Alpha LAN device                 | Internet             | Alpha WAN (local egress)                  |
| Beta LAN device (normal)         | Internet             | Beta WAN (local egress)                   |
| Beta Streaming Media Player      | Internet             | VPN -> Alpha WAN (remote egress)          |
| Alpha LAN device                 | Beta LAN             | VPN tunnel                                |
| Beta LAN device                  | Alpha LAN            | VPN tunnel                                |

**Key Points:**
- Default routing is split tunnel - each site maintains its own Internet breakout
- A UniFi Policy-Based Route (PBR) is configured at Beta so that specific devices (Streaming Media Players) have outbound Internet traffic forced through the Alpha site instead of Beta's local WAN

---

## Dynamic DNS Configuration (DuckDNS)

Both sites use DuckDNS to maintain stable hostnames for their dynamic WAN IP addresses.

### Alpha Site DynDNS Setup

Navigate to **Settings -> Internet -> WAN1 -> Dynamic DNS -> Create New**

- **Service:** Dyndns
- **Hostname:** alpha
- **Username:** nouser
- **Password:** nopass
- **Server:** `www.duckdns.org/update?domains=%h&ip=%i&token=<your_token>`

### Beta Site DynDNS Setup

Navigate to **Settings -> Internet -> WAN1 -> Dynamic DNS -> Create New**

- **Service:** Dyndns
- **Hostname:** beta
- **Username:** nouser
- **Password:** nopass
- **Server:** `www.duckdns.org/update?domains=%h&ip=%i&token=<your_token>`

**Notes:**
- `%h` is replaced by the Hostname value
- `%i` is replaced by the current public IP on the WAN interface
- Replace `<your_token>` with your actual DuckDNS token (obtain from duckdns.org)
- Both sites must update their DuckDNS records for mutual VPN connectivity

---

## Site-to-Site VPN Configuration

### Alpha Site - VPN Configuration

Navigate to **Settings -> VPN -> Site-to-Site VPN -> Create New**

**Basic Settings:**
- **VPN Type:** IPsec
- **Name:** alpha-beta
- **Pre-Shared Key:** `<generate a strong shared secret>`
- **Local IP:** 1.2.3.4 (WAN1)
- **Remote IP / Hostname:** beta.duckdns.org

**Network Configuration:**
- **VPN Method:** Route Based
- **Tunnel IP:** 192.168.230.1
- **Subnet Mask:** 255.255.255.0 (/24)
- **Remote Networks:** Static
- **Subnet:** 192.168.20.0/24

**Advanced Settings:** AUTO

### Beta Site - VPN Configuration

Navigate to **Settings -> VPN -> Site-to-Site VPN -> Create New**

**Basic Settings:**
- **VPN Type:** IPsec
- **Name:** beta-alpha
- **Pre-Shared Key:** `<use the same shared secret as Alpha site>`
- **Local IP:** 5.6.7.8 (WAN1)
- **Remote IP / Hostname:** alpha.duckdns.org

**Network Configuration:**
- **VPN Method:** Route Based
- **Tunnel IP:** 192.168.230.2
- **Subnet Mask:** 255.255.255.0 (/24)
- **Remote Networks:** Static
- **Subnet:** 192.168.10.0/24

**Advanced Settings:** AUTO

**Verification:**
- Both VPN connections should show **Online** status in the Network Overview
- Tunnel IPs should be pingable from each site

---

## Address Groups Configuration

Address groups are used in firewall rules to simplify source and destination matching.

### Alpha Site Address Groups

Navigate to **Settings -> Overview -> Network Lists -> Create New**

**S2S Alpha Address Group:**
- **Type:** IPv4 Address/Subnet
- **Address:** 192.168.10.0/24

**S2S Beta Address Group:**
- **Type:** IPv4 Address/Subnet
- **Address:** 192.168.20.0/24

### Beta Site Address Groups

Navigate to **Settings -> Overview -> Network Lists -> Create New**

**S2S Alpha Address Group:**
- **Type:** IPv4 Address/Subnet
- **Address:** 192.168.10.0/24

**S2S Beta Address Group:**
- **Type:** IPv4 Address/Subnet
- **Address:** 192.168.20.0/24

---

## Firewall Rules Configuration

Each site requires symmetric bidirectional firewall rules to allow traffic between sites.

### Alpha Site Firewall Rules

Navigate to **Settings -> Policy Engine -> Traffic & Firewall Rules -> Create New**

#### LAN In Rule: ALLOW_S2S_BETA_TO_ALPHA_LAN

- **Rule Type:** LAN In
- **Name:** ALLOW_S2S_BETA_TO_ALPHA_LAN
- **Action:** Accept
- **Protocol:** All
- **Before Predefined:** Enabled
- **Source:**
  - Source Type: List
  - Address Group: S2S Beta Address Group
  - Port List: Any
- **Destination:**
  - Destination Type: List
  - Address Group: S2S Alpha Address Group
  - Port List: Any

#### LAN Local Rule: ALLOW_S2S_BETA_TO_ALPHA_GW

- **Rule Type:** LAN Local
- **Name:** ALLOW_S2S_BETA_TO_ALPHA_GW
- **Action:** Accept
- **Protocol:** All
- **Before Predefined:** Enabled
- **Source:**
  - Source Type: List
  - Address Group: S2S Beta Address Group
  - Port List: Any
- **Destination:**
  - Destination Type: List
  - Address Group: S2S Alpha Address Group
  - Port List: Any

### Beta Site Firewall Rules

Navigate to **Settings -> Policy Engine -> Traffic & Firewall Rules -> Create New**

#### LAN In Rule: ALLOW_S2S_ALPHA_TO_BETA_LAN

- **Rule Type:** LAN In
- **Name:** ALLOW_S2S_ALPHA_TO_BETA_LAN
- **Action:** Accept
- **Protocol:** All
- **Before Predefined:** Enabled
- **Source:**
  - Source Type: List
  - Address Group: S2S Alpha Address Group
  - Port List: Any
- **Destination:**
  - Destination Type: List
  - Address Group: S2S Beta Address Group
  - Port List: Any

#### LAN Local Rule: ALLOW_S2S_ALPHA_TO_BETA_GW

- **Rule Type:** LAN Local
- **Name:** ALLOW_S2S_ALPHA_TO_BETA_GW
- **Action:** Accept
- **Protocol:** All
- **Before Predefined:** Enabled
- **Source:**
  - Source Type: List
  - Address Group: S2S Alpha Address Group
  - Port List: Any
- **Destination:**
  - Destination Type: List
  - Address Group: S2S Beta Address Group
  - Port List: Any

**Firewall Rule Notes:**
- **LAN In** rules allow traffic from the remote site to local LAN hosts
- **LAN Local** rules allow traffic from the remote site to the local gateway itself
- "Before Predefined" ensures these rules process before default deny rules
- The minimal set of firewall rules has not been fully tested; these rules are known to work

---

## Bidirectional Routing Verification

After configuring the VPN and firewall rules, verify bidirectional connectivity:

### From Alpha Site

```bash
# Ping Beta LAN gateway
ping 192.168.20.1

# Ping Beta tunnel endpoint
ping 192.168.230.2
```

### From Beta Site

```bash
# Ping Alpha LAN gateway
ping 192.168.10.1

# Ping Alpha tunnel endpoint
ping 192.168.230.1
```

---

## Policy-Based Route Configuration (Beta Site)

This section configures a specific device at Beta (Streaming Media Player) to route all Internet traffic through the Alpha site's WAN.

### Prerequisites

- Site-to-site VPN must be established and online
- Device to be routed must be assigned a static IP or identified by MAC address

### Configuration Steps

Navigate to **Settings -> Policy Engine -> Policy Table -> Create New Policy**

**Policy Configuration:**
- **Route**
- **Name:** Device Through Alpha

**Type:** Policy-Based

**Interface/VPN Tunnel:**
- **Interface:** beta-alpha (select the site-to-site VPN tunnel)
- **Kill Switch:** Unchecked (prevents traffic leakage if VPN is down. I left this unchecked to keep things simple)

**Source:**
- **Type:** Device / Network
- **Select:** beta-streaming-media-player (select the specific device from dropdown. May select multiple devices)

**Destination:**
- **Type:** Any


### Verification

From the Streaming Media Player device at Beta:

1. Check public IP address (should show Alpha site's WAN IP: 1.2.3.4)
   - Visit whatismyip.com or similar service

---

## Important Warnings

- **Do NOT enable Zone-Based Firewall:** The author attempted Zone-Based Firewall and could not get the policy-based route for the streaming device to work. Continue using traditional firewall rules.
- **Minimal Firewall Rules Not Confirmed:** The provided firewall rules are known to work, but may not be minimal. Additional testing would be required to determine the absolute minimum ruleset.
