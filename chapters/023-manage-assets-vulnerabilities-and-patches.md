# Chapter 023 - Manage Assets, Vulnerabilities, and Patches

Defenders cannot reliably protect systems they do not know about. Asset management records what an organization owns or depends on. Vulnerability management finds and prioritizes weaknesses in those assets, while patch and configuration management help reduce the risk.

These activities work as a cycle. A scan or inventory report is only a starting point. Teams still need to confirm the asset, understand its importance, choose a safe fix, apply it, and verify the result.

## Know what you are responsible for

An **asset** is something that has value or supports a service. Examples include:

- Devices such as laptops, servers, phones, printers, and network equipment.
- Software such as operating systems, applications, libraries, and firmware.
- Information such as customer records, designs, credentials, and backups.
- Services such as hosted email, cloud storage, payment processing, and support tools.
- People, facilities, and supplier relationships that a service depends on.

An asset inventory should answer practical questions: What is it? Who owns it? Where is it? What service does it support? What data does it handle? How important is it? Who maintains it? When was the record last checked?

Example inventory:

| Asset | Owner | Service or data | Importance | Update method | Last verified |
| --- | --- | --- | --- | --- | --- |
| Shop web server | Web team | Storefront and order records | High | Managed update window | 2026-12-05 |
| Staff laptop 14 | Operations lead | Internal documents | Medium | Device management | 2026-12-03 |
| Guest display tablet | Office manager | Public event schedule | Low | Manual check | 2026-11-30 |

Inventories become stale. Give each record an owner and a review trigger, such as a new device, staff departure, service change, or supplier contract ending.

## Discover and verify vulnerabilities

A **vulnerability** is a weakness that could be misused or cause harm. It may come from outdated software, unsafe settings, excessive permissions, exposed services, weak design, or a process that is easy to bypass.

Possible sources of vulnerability information include:

- Software and operating-system update notices.
- Approved vulnerability scanners and configuration checks.
- Supplier security notices.
- Internal incident reports and support tickets.
- Secure code review and testing performed within an authorized scope.

Treat a finding as a lead to verify. A scanner can produce false positives, miss systems, or identify a software version that is not actually exposed. Confirm the affected asset, software, version, configuration, exposure, and business context before scheduling a change.

Only scan systems for which you have authorization. Define the assets and methods in scope, coordinate timing, and avoid disruptive checks on fragile or critical services.

## Prioritize by risk, not by a number alone

The highest priority is not automatically the item with the largest technical score. Consider:

- **Severity:** how serious the weakness could be if misused.
- **Exposure:** whether the affected service is reachable or accessible to untrusted users.
- **Asset importance:** what service, information, or safety outcome depends on it.
- **Exploit evidence:** whether reliable information indicates active misuse or practical exploitation.
- **Existing controls:** whether segmentation, access restrictions, monitoring, or other measures reduce exposure.
- **Fixing risk:** whether the proposed change could interrupt an important service.

Example: a high-severity issue on an isolated test machine may be less urgent than a moderate issue on an internet-facing service that holds sensitive data. The decision and its reasoning should be recorded.

## Use a repeatable vulnerability lifecycle

1. **Discover:** use inventory, approved scans, supplier notices, and reports to find possible weaknesses.
2. **Verify:** confirm that the finding applies to the correct asset and understand its context.
3. **Prioritize:** consider impact, exposure, likelihood, asset importance, and available controls.
4. **Assign:** name an owner, due date, and authorized change approver.
5. **Remediate:** patch, upgrade, change configuration, restrict exposure, or replace the unsupported asset.
6. **Verify:** check the version or setting and, where appropriate, repeat the approved test.
7. **Close or track an exception:** document evidence of the fix, or record an approved temporary exception with compensating controls and a review date.
8. **Learn:** identify why the weakness existed and improve inventory, configuration, or update processes.

An exception is not the same as a fix. It is a temporary, documented decision to manage remaining risk while a fix is delayed or unavailable.

## Plan patches safely

A **patch** is a software change that may fix security weaknesses, reliability issues, or other defects. A good patch process balances speed with safe service operation.

For a routine change:

1. Confirm affected assets, dependencies, and service owners.
2. Read the change information and check for known compatibility concerns.
3. Back up important data or confirm a tested recovery path.
4. Test the patch on a suitable non-production system when practical.
5. Schedule the change and notify people who may be affected.
6. Apply it using an approved process with a rollback plan where possible.
7. Verify the service, security version, logs, and monitoring afterward.
8. Record the outcome, including any failed or deferred devices.

Urgent security updates may require a faster path. An emergency process should still identify an approver, document the reason, protect recovery options, and verify the result.

## Maintain secure configurations

Patch level is only one part of a system's security. A **secure configuration baseline** defines approved settings for a type of device or service. Examples include disabling unused services, limiting administrative access, enabling device encryption, setting audit logs, and protecting remote administration.

Use configuration changes carefully:

- Record the expected secure setting and its owner.
- Apply consistent settings with an approved management method.
- Review exceptions and remove those that are no longer needed.
- Recheck important systems after major updates or service changes.
- Avoid copying a setting blindly across systems with different purposes.

## Handle unsupported assets

Software that no longer receives security updates can accumulate weaknesses. Options include upgrading, replacing, isolating, restricting access, or retiring it. If an unsupported asset must remain temporarily, assign an owner, document why, add compensating protections, define an end date, and review the decision.

## Solved exercises

1. **Why keep an owner and last-verified date in an asset inventory?** The owner is responsible for correcting the record, and the date helps identify stale information that may hide forgotten or changed assets.
2. **A scanner reports an outdated service version. Should the team immediately close the ticket as a confirmed vulnerability?** No. Verify that the asset and version are correct, determine exposure and context, and then assess the risk.
3. **Which should be addressed first: a severe issue on an isolated test device or a moderate issue on an exposed service holding private records?** The exposed service may deserve higher priority because exposure and asset impact change the risk. Verify both findings and document the decision.
4. **A patch cannot be installed this week because it may interrupt a critical service. What is a responsible next step?** Obtain an authorized, time-limited exception, reduce exposure with suitable controls, assign a fix date, and monitor the asset until the patch is verified.
5. **Does a successful patch installation prove the risk is resolved?** Not by itself. Verify the installed version or setting, confirm the service still works, and check whether other affected assets remain.

## Solved coding challenge: prioritize fictional findings

Use fictional records to sort findings by a simple score. This demonstration is only a learning aid. Real prioritization must include exposure, service importance, fix risk, uncertainty, and an accountable owner.

```python
findings = [
    {"asset": "public shop server", "severity": 3, "exposure": 3, "importance": 3},
    {"asset": "isolated test laptop", "severity": 5, "exposure": 1, "importance": 1},
    {"asset": "staff file service", "severity": 2, "exposure": 2, "importance": 3},
]

for finding in findings:
    finding["priority_score"] = (
        finding["severity"] * finding["exposure"] * finding["importance"]
    )

findings.sort(key=lambda item: item["priority_score"], reverse=True)

for finding in findings:
    print(f"{finding['asset']}: review score {finding['priority_score']}")
```

The shop server scores 27, the file service scores 12, and the isolated test laptop scores 5. This is a transparent sorting example, not a universal formula or an automatic approval to delay lower-scored findings.

## Check your understanding

Asset and vulnerability management is a continuing loop: know what exists, verify possible weaknesses, prioritize in context, assign accountable owners, make approved changes, and confirm the result. Keep exceptions temporary and documented, and include unsupported assets in the plan.

## References

- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework); [CISA cybersecurity resources](https://www.cisa.gov/cybersecurity)
