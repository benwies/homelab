# Homelab

A long term project: running since February 2026, and I keep working on it.

My home network, built to learn security by running it myself: an OPNsense firewall and a Cisco Catalyst 2960 with separate VLANs, plus WireGuard for remote access.

![My homelab](images/homelab-setup.jpg)

## Network

```mermaid
graph TD
    NET[Internet] --> RTR[Home router]
    RTR --> SW1[TP-Link switch]
    SW1 --> FW[OPNsense firewall]
    VPN[WireGuard VPN] -.-> FW
    FW -->|VLAN trunk, firewall routes between VLANs| SW[Cisco Catalyst 2960]
    SW --> MAIN[10 MAIN]
    SW --> LAB[20 LAB]
    SW --> TOR[30 TOR]
    SW --> WLAN[40 WLAN]
    SW --> GUEST[50 GUEST]
    SW --> ADMIN[99 ADMIN]
    MAIN --> SW2[TP-Link switch]
    SW2 --> PC[PC]
```

## What's inside

| Area | What I did |
| ---- | ---------- |
| [Switch](switch/) | Cisco Catalyst 2960 with VLANs and trunks |
| [Access point](ap01/) | Raspberry Pi with private and guest WLAN |
| [VPN](wireguard/) | WireGuard with an allow list |

Network names, keys and passwords are removed or replaced.
