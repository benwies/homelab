# Access point

Raspberry Pi 4B with an external WLAN adapter. One private WLAN and one guest WLAN, each in its own VLAN, clients isolated from each other.

- [hostapd.conf](hostapd.conf): both networks, network names and passwords replaced
- [nftables.conf](nftables.conf): SSH only from the ADMIN network, blocked over IPv6
- [90-hostapd-br0](90-hostapd-br0): restarts hostapd once the bridge is up
