# Chapter 004 - Understand the Dark Web Safely

The internet is often described in layers. These terms describe how content is reached, not whether it is safe or illegal.

## Surface, deep, and dark web

- **Surface web:** pages indexed by ordinary search services and available without special access.
- **Deep web:** content not indexed for general search, such as private account pages, company portals, and subscription records. Most deep web content is ordinary and legitimate.
- **Dark web:** services intentionally reachable through specialized anonymity networks or software. Some users rely on these networks for privacy, but criminal markets and harmful material also exist there.

The deep web and dark web are not interchangeable. A private school portal is deep web content, not automatically dark web content.

## Why defenders learn about it

Criminals may advertise stolen credentials, leaked records, or fraudulent services in hidden communities. Defenders use approved intelligence providers and incident processes to learn whether an organization's information may be exposed. A mention is not proof that the data is authentic or that a particular person caused the incident.

## Personal safety and legal boundaries

Do not seek out illegal marketplaces, download unknown files, contact sellers, test stolen credentials, or pay for data. Such activity can expose a learner to malware, scams, illegal material, and legal consequences. For coursework, use fictional examples and public reports already cleared for educational use.

If an organization suspects its data is being offered for sale, preserve the report, avoid engaging with the seller, notify the security and legal teams, and follow the incident response plan.

## Reduce the chance that data becomes useful to criminals

- Use unique passwords and multifactor authentication.
- Remove unnecessary access and disable unused accounts.
- Limit the amount of personal data collected and retained.
- Encrypt sensitive data and protect encryption keys separately.
- Monitor official account alerts and respond to confirmed exposure.
- Prepare a process for notifying affected people when required.

## Solved exercises

1. **Is a password-protected company portal automatically dark web content?** No. It is generally deep web content because it is not publicly indexed.
2. **Does a listing prove that a record is authentic?** No. It must be evaluated through authorized response procedures.
3. **Should a learner try a leaked password to see if it works?** No. That would be unauthorized access. Report the exposure through the appropriate channel.
4. **What should a defender do after receiving a credible exposure alert?** Preserve the alert, inform the responsible security team, verify safely, and follow the response plan.

## Solved coding challenge: prioritize fictional exposure reports

The script below classifies mock reports for a defender's review queue. It does not access hidden services or handle real personal data.

```python
reports = [
    {"source": "mock-report-A", "data_type": "work_email", "verified": False},
    {"source": "mock-report-B", "data_type": "password_hash", "verified": True},
]

for report in reports:
    if not report["verified"]:
        next_step = "verify using approved internal process"
    elif report["data_type"] == "password_hash":
        next_step = "urgent credential and incident review"
    else:
        next_step = "assess exposure and notify the data owner"
    print(f"{report['source']}: {next_step}")
```

Report A is sent for verification. Report B receives urgent review because it is verified and involves credential material. In a real response, follow policy and do not place actual credentials in a practice script.

## Check your understanding

The dark web is a part of the internet reached through specialized privacy systems. Study the concept without visiting illegal services or interacting with unknown actors. Defenders should verify exposure through approved channels and protect identities and credentials.

## References

- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework); [OWASP Top 10](https://owasp.org/www-project-top-ten/); [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
