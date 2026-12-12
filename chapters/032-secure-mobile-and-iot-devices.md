# Chapter 032 - Secure Mobile and IoT Devices

Mobile devices and Internet of Things (IoT) devices connect people, services, sensors, and physical processes. Phones and tablets often hold work accounts and personal data. IoT devices can include cameras, printers, smart displays, sensors, building controls, and connected equipment.

These devices may have limited settings, long support lifetimes, or specialized owners. Include them in security planning rather than treating them as invisible appliances.

## Secure phones and tablets

- Use a screen lock and device encryption where supported.
- Install operating-system and application updates promptly through trusted settings.
- Install apps only from approved sources and review their requested permissions.
- Use multifactor authentication for important accounts.
- Avoid storing work secrets in personal notes or unapproved applications.
- Turn off unused wireless connections and sharing features.
- Report a lost device quickly so accounts and sessions can be protected.
- Separate work and personal data according to the organization's device policy.

Mobile device management can apply settings, check compliance, and support remote lock or erase actions. Understand what information it collects and what actions administrators can take, especially on personally owned devices.

## Understand mobile risks

Common risks include a lost phone, unsafe application permissions, phishing messages, insecure public wireless use, outdated software, weak account recovery, and sensitive notifications shown on a lock screen.

Mobile biometrics can make unlocking convenient, but users should understand the device's fallback method and follow its security policy. A biometric is not a substitute for securing the account, recovery process, or device itself.

## Inventory IoT and embedded devices

Record the device owner, purpose, location, network connection, data handled, vendor, model, firmware version, support status, and replacement plan. Include devices installed by facilities teams or suppliers, not only those purchased by IT.

Before connecting an IoT device:

1. Confirm the business purpose and responsible owner.
2. Change default credentials and disable unused accounts or services.
3. Install supported firmware and determine how updates will be received.
4. Limit network access to required destinations and management systems.
5. Avoid placing devices on the same unrestricted network as sensitive systems.
6. Enable useful logging and define who reviews alerts.
7. Confirm how data is stored, transmitted, and deleted.
8. Plan for vendor support ending and safe replacement or disposal.

## Segment devices and limit access

Place devices with similar purpose and risk into appropriate network zones. A guest display or building sensor usually does not need direct access to employee records or administrative systems. Restrict management access to authorized administrators and keep it separate from ordinary user activity where practical.

Segmentation limits pathways but does not make a vulnerable device safe. Continue to update, monitor, and review its permissions.

## Plan for end of support

If a vendor no longer provides updates, options include replacing the device, removing it, restricting its network access, disabling risky features, or isolating it while an approved replacement is prepared. Assign an owner and deadline to any temporary exception.

Before reuse or disposal, remove accounts, certificates, wireless credentials, stored data, and cloud associations using an approved reset or destruction process. Check whether the vendor account still retains access to the device.

## Solved exercises

1. **A camera uses its factory password but sits behind a firewall. Is it adequately protected?** No. Change default credentials, update it, restrict network access, and include it in the inventory. A firewall is only one layer.
2. **A personally owned phone is lost with work email signed in. What is the first step?** Report it promptly through the approved process so administrators can revoke sessions or take other authorized actions.
3. **Why should building sensors be included in the asset inventory?** They connect to networks and may process data or affect physical operations, so ownership, support, access, and recovery need to be managed.
4. **A device no longer receives updates but is required temporarily. What should the team do?** Document the exception, restrict exposure, add appropriate compensating controls, assign a replacement plan and end date, and review it regularly.
5. **Does a factory reset always prove that a device has no remaining organizational access?** No. Check accounts, certificates, management services, cloud links, and credentials using the organization's device retirement process.

## Solved coding challenge: review a mock device inventory

The example checks fictional mobile and IoT asset records for an owner, support status, and update plan. It does not discover or configure real devices.

```python
devices = [
    {"name": "staff-tablet-04", "kind": "mobile", "owner": "field team", "supported": True, "update_plan": True},
    {"name": "lobby-camera-02", "kind": "iot", "owner": "", "supported": False, "update_plan": False},
]

for device in devices:
    gaps = []
    if not device["owner"]:
        gaps.append("owner missing")
    if not device["supported"]:
        gaps.append("support status requires action")
    if not device["update_plan"]:
        gaps.append("update plan missing")

    result = ", ".join(gaps) if gaps else "sample checks passed"
    print(f"{device['name']} ({device['kind']}): {result}")
```

The tablet passes the sample checks. The camera needs an owner, a support decision, and an update plan. A real assessment should also check network access, credentials, data handling, logging, and physical placement.

## Check your understanding

Protect mobile and IoT devices by knowing what they are, who owns them, what they connect to, and how they will be updated, monitored, and retired. Limit permissions and network pathways, and treat unsupported devices as risks that need an owner and a dated plan.

## References

- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework); [CISA cybersecurity resources](https://www.cisa.gov/cybersecurity); [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
