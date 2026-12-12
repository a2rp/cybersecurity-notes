# Chapter 005 - Learn Networking Foundations

A network lets devices exchange information. Security teams need networking basics to understand where data travels, where controls apply, and why a device may be reachable.

## Identify common network parts

- **Endpoint:** a laptop, phone, server, printer, or other connected device.
- **Switch:** connects devices within a local network.
- **Router:** forwards traffic between networks.
- **Access point:** connects wireless devices to a local network.
- **Firewall:** applies rules that allow or block traffic.
- **DNS resolver:** finds an address associated with a domain name.
- **DHCP service:** can assign network configuration to devices automatically.

An office laptop may connect by Wi-Fi to an access point, receive an address through DHCP, ask DNS for a service address, and send traffic through a router and firewall.

## Addresses and names

An IP address identifies a network interface for communication. IPv4 addresses look like four numbers separated by dots. IPv6 uses a longer hexadecimal format. A MAC address identifies a network interface at the local-link level. A domain name is a human-readable name that DNS can resolve to addresses.

These identifiers have different roles. A domain name is not an IP address, and a MAC address normally does not route across the public internet.

## Packets and paths

Applications divide information into packets or segments for transfer. Network equipment forwards traffic according to addressing and routing information. A path can include a local device, access point, router, service provider, and remote server.

Encryption protects content in transit from many observers, but it does not hide every fact. Network metadata may still reveal addresses, timing, and traffic volume.

## Segmentation and least privilege

Organizations divide networks into zones so that a problem in one area does not automatically grant access everywhere. A guest Wi-Fi zone should not normally reach internal finance systems. Firewall rules and identity checks enforce boundaries.

## Solved exercises

1. **Which device commonly forwards traffic between networks?** A router.
2. **What does DNS help a device find?** The address associated with a domain name.
3. **Does a MAC address normally identify a device across the public internet?** No. It is used on a local network link.
4. **Why separate a guest network from internal systems?** Segmentation limits access and can reduce the impact of a compromised guest device.

## Solved coding challenge: check whether sample addresses are private

Use Python's standard library to classify fictional addresses. The script only checks the strings provided to it and sends no network traffic.

```python
from ipaddress import ip_address

samples = ["192.168.1.12", "8.8.8.8", "10.20.30.40"]

for value in samples:
    address = ip_address(value)
    scope = "private-use" if address.is_private else "not private-use"
    print(f"{address}: {scope}")
```

The first and third addresses are private-use ranges. The public resolver address is not classified as private. Address classification does not prove that a device is safe or owned by a particular person.

## Check your understanding

Networking concepts explain how devices are named, addressed, connected, and separated. Learn the normal path of traffic before studying security controls, and remember that encryption protects content while segmentation limits reachability.

## References

- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework); [CISA cybersecurity resources](https://www.cisa.gov/cybersecurity)
