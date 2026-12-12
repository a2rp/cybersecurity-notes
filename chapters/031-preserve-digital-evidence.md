# Chapter 031 - Preserve Digital Evidence

Digital forensics is the careful collection, preservation, and examination of digital information to answer an authorized question. Evidence may help an organization understand an incident, support recovery, or meet an investigation requirement.

The goal is not to collect everything. Collect only what is authorized and relevant, protect it from unnecessary changes, and record how it was handled.

## Begin with authority and scope

Before collecting or examining data, confirm:

- Who authorized the work and what systems are in scope.
- What question the investigation is intended to answer.
- Which collection methods are allowed.
- Who may access collected information.
- How evidence will be stored and retained.
- When to stop and who to contact if the scope changes.

Workplace devices, personal accounts, cloud services, and third-party systems may involve privacy, contractual, or legal requirements. Escalate to the responsible security, privacy, legal, or incident lead. Do not access a system merely because a credential or device is available.

## Preserve before changing

Ordinary actions can change evidence. Restarting a device, deleting a file, running cleanup software, opening an attachment, or changing account settings may alter useful records.

Follow the incident lead's instructions. In a suspected compromise, containment and service safety may take priority, but responders should choose actions deliberately and document what changed. Do not delay urgent safety action to preserve data when people or critical services are at risk.

For any collected item, record:

- A unique evidence identifier.
- What the item is and where it came from.
- Who collected it and under whose authority.
- The date and time, including time zone if known.
- The method and tools used.
- The item's condition and any actions taken.
- Where it was stored and who had access.
- Transfers, copies, examinations, and final disposition.

## Chain of custody

A **chain of custody** is the documented record of who handled evidence, when they handled it, and what they did. It helps show that an item was controlled and changes were tracked.

Use a transfer log, secure storage, access control, and tamper-evident procedures appropriate to the case. If an error occurs, record it accurately and notify the responsible lead. Never rewrite a record to make the history appear perfect.

## Integrity checks and working copies

A cryptographic hash can help detect whether a file changes between two recorded checks. Calculate it using an approved process and record the algorithm, tool, time, and result. Matching hashes support a claim that the compared copies have the same bytes, but a hash alone does not establish where the file came from or who collected it.

Keep an original or preserved copy protected and perform analysis on a working copy when the process allows it. Document how the copy was made and verify it according to the investigation procedure.

## Build a reliable timeline

Logs from different systems may use different time zones, clock settings, or timestamp precision. Record the original timestamp and source. When normalizing a timeline, keep the original value and document the conversion, time zone, and uncertainty.

A timeline can show the order of observations, such as a sign-in alert followed by a session revocation. It does not prove that one event caused another or identify a person with certainty.

## Protect privacy and sensitive information

Investigation records may contain personal messages, credentials, health details, customer data, or information unrelated to the incident. Limit collection and access to the approved purpose. Do not paste sensitive evidence into broad chat channels, personal storage, or unapproved tools.

Set retention and disposal requirements with the responsible organization role. Keep notes factual, distinguish observation from interpretation, and avoid speculative attribution.

## Evidence notes: facts and analysis

Separate these categories in notes:

- **Observation:** what a log, file, alert, or person directly showed.
- **Action:** what the responder did and when.
- **Interpretation:** what the observation may mean.
- **Uncertainty:** what is not yet known or could have another explanation.

Example: "The account log recorded a successful sign-in at 09:42 UTC from a new device" is an observation. "The account owner was compromised" is a conclusion that needs more evidence.

## Solved exercises

1. **A responder finds a suspicious file. Should they open it to see what it does?** Not without authorization and a safe procedure. Opening it may execute code or alter evidence. Preserve details and follow the incident lead's instructions.
2. **Two copies have the same recorded cryptographic hash. What does that support?** It supports that the compared contents match at the time of calculation. It does not prove who created or collected the file.
3. **A system clock may be wrong. What should a timeline record?** Preserve the original timestamp and source, note the suspected clock difference, and document any normalized time and assumptions.
4. **Why record an evidence transfer even when the same team member hands it to a colleague?** The transfer record shows who controlled the item and when, helping preserve a traceable handling history.
5. **A log shows a sign-in from a new location. Does that prove who used the account?** No. It is an observation that needs context and corroboration. Location can be approximate or affected by network routing.

## Solved coding challenge: validate a mock evidence log

The script checks fictional evidence records for a few required documentation fields and sorts them by collection time. It does not collect or inspect real evidence.

```python
evidence_log = [
    {"id": "E-02", "item": "mock sign-in export", "collector": "Ravi", "time": "2026-12-07 10:15", "storage": "restricted case folder"},
    {"id": "E-01", "item": "mock alert record", "collector": "Mina", "time": "2026-12-07 09:40", "storage": "restricted case folder"},
    {"id": "E-03", "item": "mock device note", "collector": "", "time": "2026-12-07 10:20", "storage": ""},
]

required = ["id", "item", "collector", "time", "storage"]

for record in sorted(evidence_log, key=lambda entry: entry["time"]):
    missing = [field for field in required if not record.get(field)]
    status = "complete" if not missing else f"missing: {', '.join(missing)}"
    print(f"{record['id']} at {record['time']}: {status}")
```

The first two records have the required fields. The third is missing a collector and storage location. In a real investigation, correct the gap through a documented update and notify the responsible lead rather than silently changing history.

## Check your understanding

Evidence handling depends on authority, minimization, preservation, controlled access, accurate notes, and a traceable chain of custody. Keep observations separate from conclusions and follow the incident lead's instructions when containment or safety requires a change.

## References

- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework); [NIST incident response guidance](https://csrc.nist.gov/pubs/sp/800/61/r2/final); [SWGDE resources](https://www.swgde.org/documents/)
