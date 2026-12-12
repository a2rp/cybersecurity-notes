# Chapter 033 - Protect Physical Spaces and Devices

Cybersecurity also depends on the physical places where people work and where systems, devices, and records are stored. Someone with direct access to a laptop, server, network cabinet, or printed document may bypass protections that work well over the network.

Physical security uses people, processes, and building controls to reduce unauthorized access, damage, theft, and interruption.

## Control access to spaces

Identify which spaces need access restrictions, such as offices, records rooms, network closets, labs, and data centers. Give access according to job need and remove it when that need ends.

- Use badges, keys, or other approved access methods.
- Do not lend personal access badges or share entry codes.
- Report lost keys or badges promptly.
- Escort visitors in restricted areas and use a visitor record where appropriate.
- Challenge unexpected entry politely by following the organization's procedure.
- Do not hold a secure door open for an unknown person just because they appear to be in a hurry.
- Review access lists and temporary permissions regularly.

Tailgating occurs when someone follows an authorized person through a controlled entrance without using their own authorization. Be courteous, but do not bypass the access process. Direct the person to reception or the approved check-in method.

## Protect devices and work areas

- Lock the screen when leaving a device unattended.
- Store portable devices securely when not in use.
- Position screens and documents to limit viewing by passersby.
- Secure network and server equipment in controlled areas.
- Keep cables, removable media, and backup devices protected from theft or damage.
- Use approved equipment and report unknown devices connected to a computer or network.
- Remove sensitive papers from shared printers and dispose of them using the approved process.

For remote work, protect devices from theft and casual viewing. Avoid leaving a laptop visible in a parked vehicle, and do not discuss confidential information where others can hear it.

## Protect removable media and printed records

USB drives and other removable storage can be lost, copied, or used to introduce unsafe files. Use approved media only when needed, protect sensitive data, scan or inspect according to policy, and keep a record of custody for important media. Do not connect found media to a computer to discover its owner.

Printed records should follow the same sensitivity rules as digital records. Store them securely, share only with approved people, and dispose of them using a method suitable for their sensitivity.

## Plan for physical and environmental hazards

Physical events such as fire, water leaks, overheating, power loss, construction, or theft can disrupt systems and destroy data. Consider:

- Fire detection and suppression appropriate to the location.
- Power protection and a safe shutdown process.
- Temperature and water monitoring for equipment rooms.
- Secure storage for backups and replacement equipment.
- Alternate work arrangements for essential services.
- Building access and emergency contact procedures.

These controls should align with the organization's recovery plan. A fire-safe room does not replace off-site or otherwise separate recovery copies.

## Respond to a physical security concern

Report a lost badge, unknown visitor, missing device, suspicious cable, or damaged equipment through the approved channel. Include the location, time, device or area, and actions already taken. Do not confront a potentially dangerous person or investigate beyond your role.

If a device containing sensitive information is missing, treat it as a security incident. Follow the response process to revoke access, assess possible exposure, preserve relevant records, and notify the responsible owners.

## Solved exercises

1. **A visitor follows an employee through a badge-controlled door. What should the employee do?** Follow the local procedure, such as directing the visitor to reception or notifying security, without creating an unsafe confrontation.
2. **Why lock a screen when stepping away for a short time?** It prevents nearby people from using the active session or viewing information without authorization.
3. **A person finds an unmarked USB drive in a meeting room. Should they plug it in to identify its owner?** No. Give it to the designated support or security contact using the approved lost-media process.
4. **A locked equipment room has no water or temperature monitoring. Is the equipment fully protected?** No. Access control reduces unauthorized entry, but environmental hazards need separate safeguards and recovery planning.
5. **A staff badge is lost but the employee still has a spare key. What should happen?** Report the lost badge promptly, revoke or replace it according to the access process, and confirm whether the physical access list must be updated.

## Solved coding challenge: review a mock physical-access checklist

This script reviews fictional locations for an owner, visitor process, and environmental review. It does not control a door or access system.

```python
areas = [
    {"name": "server closet", "owner": "IT lead", "visitor_process": True, "hazard_review": True},
    {"name": "records room", "owner": "", "visitor_process": False, "hazard_review": True},
]

for area in areas:
    gaps = []
    if not area["owner"]:
        gaps.append("owner missing")
    if not area["visitor_process"]:
        gaps.append("visitor process missing")
    if not area["hazard_review"]:
        gaps.append("hazard review needed")

    result = ", ".join(gaps) if gaps else "sample checks passed"
    print(f"{area['name']}: {result}")
```

The server closet passes the sample checks. The records room needs an owner and visitor process. The checklist is only a starting point; an actual review should also confirm who has access, how it is removed, how devices and records are stored, and how emergencies are handled.

## Check your understanding

Physical safeguards protect rooms, people, equipment, and records from unauthorized access and disruption. Use controlled entry, visitor procedures, secure device habits, safe media handling, and environmental planning, then report concerns promptly through the approved process.

## References

- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework); [CISA cybersecurity resources](https://www.cisa.gov/cybersecurity)
