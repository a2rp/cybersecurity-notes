# Chapter 013 - Protect Wi-Fi and Wireless Networks

Wi-Fi carries data through radio signals, so nearby devices may observe that a network exists even when they cannot join it. Strong configuration and careful user behavior help protect wireless access.

## Wireless risks to recognize

- **Weak or shared credentials:** a password reused widely is difficult to revoke safely.
- **Rogue access point:** an unauthorized wireless device is connected to an organization's network.
- **Look-alike network:** a malicious network uses a name similar to a trusted one to mislead users.
- **Unpatched access point:** outdated firmware may contain known weaknesses.
- **Poor segmentation:** guest devices can reach internal resources they do not need.
- **Lost or misconfigured device:** a device may retain saved network credentials or expose a management interface.

These descriptions support awareness and defense. Do not create a look-alike network or interfere with a network you do not own.

## Safer wireless setup

- Use current strong Wi-Fi security supported by the equipment, preferably WPA3 or a properly configured WPA2 mode.
- Use a unique administrator password for the access point and change default management credentials.
- Keep firmware updated through the vendor's normal process.
- Use a separate guest network with restricted access to internal devices.
- Disable features that are not needed and limit management access to trusted devices.
- Use enterprise authentication for managed organizations where appropriate.
- Review connected device lists and investigate unknown entries through the owner-approved process.

## Safer use on public Wi-Fi

Confirm the network name with staff or posted information. Use HTTPS, keep device sharing disabled on untrusted networks, install operating system updates, and avoid ignoring certificate warnings. A VPN may protect some traffic on an untrusted network, but it does not stop phishing or malware on the device.

## Solved exercises

1. **Why separate guest Wi-Fi?** It limits guest devices from reaching internal resources.
2. **Does a hidden network name provide strong protection?** No. It is not a substitute for strong authentication and encryption.
3. **What should an employee do after seeing an unknown device on managed Wi-Fi?** Record the observation and report it to the network owner for verification.
4. **Does a VPN make a compromised laptop safe?** No. It protects certain network paths but does not fix malware or unsafe behavior on the endpoint.

## Solved coding challenge: review fictional access point settings

Flag a few mock configuration records for human review. This script does not connect to a wireless network.

```python
access_points = [
    {"name": "Office", "security": "WPA3", "default_admin_password": False, "guest_isolated": True},
    {"name": "Guest", "security": "open", "default_admin_password": True, "guest_isolated": False},
]

for item in access_points:
    issues = []
    if item["security"] == "open":
        issues.append("wireless encryption is missing")
    if item["default_admin_password"]:
        issues.append("replace default management credentials")
    if item["name"] == "Guest" and not item["guest_isolated"]:
        issues.append("review guest network isolation")
    print(f"{item['name']}: {issues or ['no listed issue']}")
```

The Office record has no listed issue. The Guest record is flagged for missing encryption, default management credentials, and lack of guest isolation. A real review should verify the device and configuration with its owner.

## Check your understanding

Wireless security depends on strong authentication, encryption, updated equipment, restricted management access, and segmentation. Treat unknown networks and devices cautiously, and report findings rather than attempting to test or disrupt them.

## References

- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework); [CISA cybersecurity resources](https://www.cisa.gov/cybersecurity)
