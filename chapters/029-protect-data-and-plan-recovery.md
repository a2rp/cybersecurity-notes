# Chapter 029 - Protect Data and Plan Recovery

Data protection is the practice of keeping information appropriate, accurate, available, and used only for an approved purpose. Recovery planning prepares an organization to continue important work when a system or supplier is disrupted.

Good plans include people, decisions, communication, and practice. A backup by itself does not make a service recoverable.

## Know and classify the data

Start by identifying what information exists, who owns it, where it is stored, who uses it, and what harm could result if it is exposed, changed, lost, or unavailable.

A small organization might use a simple classification scheme:

- **Public:** approved for general release, such as a published event schedule.
- **Internal:** intended for staff or members, such as a working calendar.
- **Confidential:** limited to approved roles, such as customer contact records.
- **Highly restricted:** access is tightly limited and monitored, such as identity or payment-related records.

The labels should have clear handling rules. Do not create labels people cannot understand or apply consistently. A classification should influence access, sharing, storage, retention, and disposal decisions.

## Minimize and manage the data lifecycle

Collect only information needed for a clear purpose. Fewer unnecessary records mean fewer records to expose, secure, correct, retain, and delete.

Think about the data lifecycle:

1. **Collect:** explain the purpose and avoid unnecessary fields.
2. **Use:** grant access only to approved users and tasks.
3. **Store:** select approved locations and apply appropriate protections.
4. **Share:** verify the recipient and use an approved transfer method.
5. **Retain:** keep information only as long as needed or required.
6. **Dispose:** delete or securely destroy data and unneeded copies according to policy.

Data can remain in exports, email attachments, logs, test files, and backups. Include those copies in the handling plan. Use fictional or minimized data in development and training environments.

## Protect confidentiality, integrity, and availability

- **Confidentiality:** limit access, encrypt appropriate data, and review sharing.
- **Integrity:** restrict changes, keep audit trails, and use approved change processes.
- **Availability:** design for expected interruptions, protect backups, and rehearse restoration.

Encryption is only one control. It does not replace permissions, safe data handling, secure key management, or correct deletion.

## Backups and restoration

A backup is a recoverable copy of information or configuration. A backup process should answer:

- What must be backed up and how often?
- Who owns the backup and monitors failures?
- Where are copies stored and who can change or delete them?
- How are backup credentials protected?
- How long are backups retained?
- When was a restore last tested, and what were the results?

Protect backup copies from the same ordinary accounts that operate the primary system. Consider offline, immutable, or otherwise separated copies where appropriate. A backup that can be silently altered or deleted by a compromised production account may not help during an attack.

Test restoration, not only backup creation. Confirm that the data is readable, the application can use it, and the recovery steps are known. Record what was restored, how long it took, what failed, and what should improve.

## Recovery objectives

- **Recovery point objective (RPO):** the maximum amount of data loss, measured in time, that the organization can tolerate. An RPO of four hours means the organization aims not to lose more than roughly four hours of updates.
- **Recovery time objective (RTO):** the target time to restore a service after disruption. An RTO of one business day means the service should be restored within that target.

These are targets that guide architecture and planning. They are not guarantees. A service owner should agree on objectives based on impact, cost, dependencies, and realistic recovery capability.

Example: a small appointment calendar might accept an RPO of one day and an RTO of one business day. A live booking service might need shorter objectives because lost bookings directly affect customers and revenue.

## Business continuity and disaster recovery

**Business continuity** plans how important work continues during a disruption. It can include alternate communication, manual processes, supplier contacts, staff roles, and priorities for limited resources.

**Disaster recovery** focuses on restoring systems, data, and technology services. It includes dependencies, recovery order, technical steps, validation, and return to normal operation.

Useful plan elements include:

- Named decision-makers, deputies, and contact methods.
- Essential services and their dependencies.
- Recovery order and target objectives.
- Backup locations and restoration instructions.
- Supplier support and escalation paths.
- Alternative ways to serve users during an outage.
- Criteria to declare an incident and authorize recovery.
- Validation steps before users return to the restored service.

Keep plans accessible if the main identity or file service is unavailable. Protect printed or offline copies because they may contain sensitive contact and recovery details.

## Practice and improve

Run a discussion exercise or a controlled restore test. Example scenarios include accidental deletion, a lost administrator account, a supplier outage, ransomware, or a damaged office network.

After each exercise, record what happened, what assumptions were wrong, how long decisions and tasks took, and which action has an owner and due date. Update the plan and test important changes again.

## Solved exercises

1. **Why classify data before choosing storage and sharing settings?** Classification connects the sensitivity and business value of data to suitable access, storage, retention, and sharing controls.
2. **A backup job reports success every night. Does that prove the service can be recovered?** No. The organization must test that data and configuration can be restored and that the service works afterward.
3. **A service has an RPO of eight hours. What does that describe?** The target maximum amount of data loss measured in time, not the time required to restore the service.
4. **A service has an RTO of six hours. What does that describe?** The target time to restore the service after a disruption, not the amount of data that may be lost.
5. **Why should backup access be separated from routine production access?** If a production account is compromised, separated backup controls make it harder for the same attacker to delete every recovery copy.

## Solved coding challenge: review a mock recovery plan

The script checks fictional service records for missing recovery fields. It does not connect to storage or test a real backup.

```python
services = [
    {"name": "appointment calendar", "rpo_hours": 24, "rto_hours": 8, "restore_tested": True, "owner": "office lead"},
    {"name": "order service", "rpo_hours": 2, "rto_hours": 4, "restore_tested": False, "owner": ""},
]

for service in services:
    gaps = []
    if service["rpo_hours"] is None:
        gaps.append("RPO not set")
    if service["rto_hours"] is None:
        gaps.append("RTO not set")
    if not service["restore_tested"]:
        gaps.append("restore test needed")
    if not service["owner"]:
        gaps.append("owner missing")

    result = ", ".join(gaps) if gaps else "sample plan fields present"
    print(f"{service['name']}: {result}")
```

The calendar has the listed fields and a tested restore. The order service needs a restore test and an owner. The script does not decide whether the targets are realistic; service owners must agree on them and exercise the recovery plan.

## Check your understanding

Protect data throughout its lifecycle, minimize unnecessary copies, and choose controls based on sensitivity and purpose. Define recovery objectives with service owners, protect backups from production compromise, test restoration, and rehearse how people will continue essential work.

## References

- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework); [CISA #StopRansomware Guide](https://www.cisa.gov/stopransomware/ransomware-guide)
