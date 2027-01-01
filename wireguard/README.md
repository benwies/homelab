# WireGuard VPN

My only way into the lab from outside. It runs directly on the firewall.

- One key pair per device, so I can revoke a lost one
- Split tunnel: only lab traffic goes through the VPN
- Dynamic DNS and a single forwarded UDP port
- Allow list: management web interfaces, SSH only from my laptop, home network blocked
- SSH on the firewall accepts keys only

I tested it from an external network: the allowed services are reachable, the access point is not.

```ini
[Interface]
PrivateKey = <client private key>
Address = 10.10.50.x/32

[Peer]
PublicKey = <firewall public key>
Endpoint = <dynamic dns name>:<port>
AllowedIPs = 10.10.0.0/16
```
