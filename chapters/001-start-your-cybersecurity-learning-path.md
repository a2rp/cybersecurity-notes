# Chapter 001 - Start Your Cybersecurity Learning Path

Cybersecurity is the practice of protecting devices, applications, networks, and information from misuse, disruption, and unauthorized access. It includes technology, people, processes, and careful decision-making.

## The three protection goals

The CIA triad is a simple way to describe what security work protects:

- **Confidentiality:** information is seen only by people and systems that should see it. Encryption and access permissions support confidentiality.
- **Integrity:** information stays correct and changes are authorized. Checks, approvals, and audit logs support integrity.
- **Availability:** systems and information are accessible when needed. Backups, monitoring, and recovery plans support availability.

For a student portal, confidentiality protects grades, integrity prevents unauthorized grade changes, and availability keeps the portal usable during exams.

## Learn in a safe order

1. Learn common security terms and the value of information.
2. Understand networks, web applications, and common defensive controls.
3. Practice password hygiene, patching, backups, and secure configuration.
4. Learn how defenders monitor events and respond to incidents.
5. Study testing methods only inside systems you own or have written permission to assess.

Use a local virtual lab or deliberately vulnerable training application that is isolated from real accounts and production networks. Never test a public system just because it is reachable.

## Think in assets, threats, weaknesses, and controls

- An **asset** is something valuable, such as customer records or a laptop.
- A **threat** is a possible cause of harm, such as a stolen device or a malicious attachment.
- A **vulnerability** is a weakness that could be used, such as an unpatched application.
- A **risk** combines the likelihood of an event with its impact.
- A **control** reduces likelihood or impact, such as multifactor authentication or tested backups.

Example: a company laptop holds customer data. Theft is a threat, unencrypted storage is a weakness, and full-disk encryption plus remote account revocation are controls.

## Beginner security habits

- Use unique passwords stored in a reputable password manager.
- Turn on multifactor authentication for important accounts.
- Install security updates from trusted system settings.
- Keep at least one backup that is protected from routine account access.
- Verify unexpected requests through a separate trusted channel.
- Collect only data that is needed and grant the minimum access required.
- Record what happened before changing a system during an incident.

## A small risk register

Keep a short table with the asset, risk, likelihood, impact, owner, and next action. Use simple labels consistently, for example low, medium, and high. A risk rating guides attention; it is not a guarantee that an event will or will not happen.

## Solved exercises

1. **Which CIA goal is helped by a tested backup?** Availability, because the service can be restored after data loss.
2. **Is an unpatched server a threat or a vulnerability?** It is a vulnerability. A threat might exploit it.
3. **Give one confidentiality control.** Restrict access to approved users and protect stored data with encryption.
4. **May a learner scan a company system without permission?** No. Practice only on owned systems or within explicit written authorization.

## Solved coding challenge: classify simple risks

Create a harmless study script that assigns a priority score from likelihood and impact. It does not inspect devices or networks.

```python
risks = [
    {"asset": "student laptop", "likelihood": 2, "impact": 3},
    {"asset": "shared admin account", "likelihood": 3, "impact": 5},
]

for risk in risks:
    score = risk["likelihood"] * risk["impact"]
    priority = "high" if score >= 12 else "medium" if score >= 6 else "low"
    print(f"{risk['asset']}: score={score}, priority={priority}")
```

The shared admin account scores 15 and is high priority. The laptop scores 6 and is medium priority. Real risk scoring should also consider context and existing controls.

## Check your understanding

Security starts with protecting important assets and reducing risk. Learn the concepts first, practice only in authorized environments, and use confidentiality, integrity, and availability to explain why a control matters.

## References

- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework); [CISA cybersecurity resources](https://www.cisa.gov/cybersecurity)
