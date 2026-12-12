# Chapter 026 - Secure Endpoints and Operating Systems

An **endpoint** is a device that connects to an organization's services or network, such as a laptop, desktop, phone, tablet, or server. Endpoints store information, run applications, and use accounts, so one poorly protected device can create risk for many services.

Endpoint security combines updates, secure configuration, access control, monitoring, backups, and safe user behavior. No single tool prevents every incident.

## Start with a device inventory and owner

For each organization-managed device, record its owner, purpose, operating system, support status, data sensitivity, security-management method, and last check date. Remove devices from the inventory only after confirming that they have been returned, retired, or securely reassigned.

Personal devices used for work need clear rules. Decide which work data may be accessed, how updates and screen locks are handled, how lost devices are reported, and how organizational access can be removed without unnecessarily exposing personal information.

## Apply a secure baseline

A baseline is an approved set of settings for a device type. A practical starting checklist includes:

- Install operating-system and application updates through trusted tools.
- Enable device encryption and protect recovery keys.
- Use a screen lock with a reasonable timeout.
- Use a standard account for everyday work and reserve administration for approved tasks.
- Enable the host firewall and endpoint protection that the organization supports.
- Remove or disable software and services that are not needed.
- Enable security logging and protect logs from ordinary user changes where practical.
- Restrict remote access and require strong identity checks.
- Keep a recovery path and verify that important data can be restored.
- Securely erase or reset devices before reuse or disposal, following the organization process.

Settings should fit the device's role. A public kiosk, a developer workstation, and a database server have different requirements. Document exceptions and assign them an owner and review date.

## Updates and software safety

Updates may fix security weaknesses, so delays leave known gaps open. Use supported software and a defined update process. Test important changes where practical, but do not let testing become an indefinite reason to postpone urgent security fixes.

Install applications from approved sources. Review publisher and purpose, avoid unexpected attachments or installers, and remove applications no longer needed. For organization devices, software inventory and approved installation methods help reduce untracked tools.

## Understand endpoint protection tools

- **Antivirus or antimalware protection** detects or blocks known and suspicious malicious files or behavior.
- **Endpoint detection and response (EDR)** collects endpoint activity and helps defenders investigate and respond to suspicious behavior.
- **Host firewall** limits network connections to or from a device according to rules.
- **Device management** applies approved settings, tracks compliance, and supports actions such as locking or wiping a lost organization device.

These tools provide signals and controls, not certainty. They can miss activity, generate false alerts, or be misconfigured. Keep them updated, restrict who can change their settings, and follow the organization's alert and incident procedures.

## Recognize malware and suspicious behavior

**Malware** is software intended to cause harm or perform unauthorized actions. Examples include ransomware, spyware, credential theft tools, and remote-access malware. Malware may arrive through deceptive attachments, unsafe downloads, compromised software, or stolen credentials.

Possible warning signs include unexpected encryption or file changes, unfamiliar sign-in prompts, security tools becoming disabled, unusual pop-ups, unexplained performance changes, or alerts from endpoint protection. A warning sign does not prove infection, but it should be reported and checked.

If you suspect a work device is infected:

1. Stop entering passwords or sensitive data on it.
2. Report the alert through the approved security channel and provide the device name and time.
3. Follow the incident lead's instructions about network isolation or shutdown. Do not improvise actions that could destroy evidence or interrupt critical services.
4. Use a separate trusted device to change credentials if the response team advises it.
5. Do not delete files, run random cleanup tools, or forward suspicious content to coworkers.
6. Wait for authorized staff to investigate, rebuild, restore, and verify the device.

For a personal device, contact the relevant service provider or trusted support professional. Avoid copying suspected malware to another device.

## Protect portable devices

Laptops and phones can be lost or stolen. Reduce harm by encrypting storage, using a strong screen lock, enabling approved location or remote-lock features, limiting local sensitive data, and reporting loss promptly. A remote wipe can help but may fail if the device is offline, so it does not replace encryption and access revocation.

## Solved exercises

1. **Why use a standard account for routine work?** It limits the changes malware or mistakes can make without a separate approved elevation step.
2. **A laptop has current security software but is several releases behind on operating-system updates. Is it fully protected?** No. Endpoint tools do not replace timely updates and secure configuration.
3. **A user sees files unexpectedly renamed and an endpoint alert. Should they download a cleanup utility from a search result?** No. They should stop using the device and report it through the approved process, then follow authorized response instructions.
4. **Does remote wipe guarantee that data on a lost phone is safe?** No. The phone may be offline or unreachable. Encryption, strong authentication, prompt reporting, and access revocation are also needed.
5. **Why record an exception to the device baseline?** The record identifies the reason, owner, compensating measures, and review date so the exception does not become invisible permanent risk.

## Solved coding challenge: review a fictional endpoint baseline

Check a mock device record against a short list of required settings. The script uses fictional data and does not inspect or change a real computer.

```python
device = {
    "name": "training-laptop-01",
    "disk_encryption": True,
    "screen_lock": True,
    "firewall": True,
    "updates_current": False,
    "standard_daily_account": True,
}

required_controls = [
    "disk_encryption",
    "screen_lock",
    "firewall",
    "updates_current",
    "standard_daily_account",
]

missing = [control for control in required_controls if not device.get(control, False)]

if missing:
    print(f"Review {device['name']}: missing or failed controls: {', '.join(missing)}")
else:
    print(f"{device['name']} meets this sample checklist")
```

The report identifies `updates_current` as the failed control. This checklist is only an example and does not replace an approved device baseline or a real compliance check.

## Check your understanding

Protect endpoints with supported software, updates, secure settings, limited privileges, monitoring, and recovery planning. If a device may be compromised, report it and follow the authorized incident process rather than improvising cleanup.

## References

- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework); [CISA cybersecurity resources](https://www.cisa.gov/cybersecurity); [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
