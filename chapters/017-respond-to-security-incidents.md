# Chapter 017 - Respond to Security Incidents

Incident response is a coordinated process for limiting harm, restoring safe operations, and learning from a security event. Preparation matters because decisions made under pressure are easier when roles and contacts are already known.

## Prepare before an incident

Maintain a response plan, contact list, asset inventory, tested backups, logging, communication templates, and clear decision authority. Rehearse scenarios such as a lost device, compromised account, data exposure, or service outage.

## A practical response lifecycle

1. **Detect and report:** receive a report or alert and preserve initial details.
2. **Triage and analyze:** confirm scope, affected assets, impact, and confidence.
3. **Contain:** limit further harm using approved actions, such as disabling a compromised account or isolating an affected endpoint.
4. **Eradicate and remediate:** remove the cause, close the weakness, and rotate exposed credentials as directed.
5. **Recover:** restore from trusted sources, monitor closely, and confirm with service owners.
6. **Learn:** record what worked, what failed, and which actions should change.

Containment must consider business and safety impact. Do not power down or alter a system automatically if doing so could destroy important evidence or create a safety issue. Follow the incident lead's plan.

## Preserve evidence responsibly

Record who collected each item, when, from which system, and how it was stored. Limit access, protect copies from alteration, and preserve original records when possible. Do not collect more personal data than needed. Follow organizational, legal, and regulatory requirements.

## Communicate clearly

Use approved channels and a designated spokesperson. Share facts, known impact, actions taken, and next update time. Separate confirmed information from assumptions. Do not post incident details publicly or send sensitive artifacts to broad groups.

## Solved exercises

1. **Why prepare contacts and authority before an incident?** It reduces delay and confusion when quick decisions are needed.
2. **What is containment meant to do?** Limit ongoing harm while preserving a path to investigate and recover.
3. **Should analysts silently alter original evidence?** No. Preserve originals and document handling steps.
4. **What should an incident update distinguish?** Confirmed facts, current uncertainty, actions taken, and next steps.

## Solved coding challenge: sort a fictional incident timeline

Sort mock events chronologically so responders can review what happened. The sample contains fictional data only.

```python
from datetime import datetime

events = [
    {"time": "2026-04-03 10:12", "event": "account disabled"},
    {"time": "2026-04-03 09:50", "event": "unusual sign-in alert"},
    {"time": "2026-04-03 10:02", "event": "owner notified"},
]

events.sort(key=lambda item: datetime.strptime(item["time"], "%Y-%m-%d %H:%M"))

for item in events:
    print(f"{item['time']} - {item['event']}")
```

The output lists the alert first, then notification, then account disabling. A timeline helps organize facts but does not establish cause or attribution.

## Check your understanding

Respond through a prepared and documented process. Triage carefully, contain with awareness of business impact, preserve evidence, communicate verified facts, and review the response afterward.

## References

- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework); [NIST incident response guidance](https://csrc.nist.gov/pubs/sp/800/61/r2/final); [CISA incident response](https://www.cisa.gov/topics/cyber-threats-and-advisories/incident-response)
