# Chapter 002 - Recognize Cybercrime and Report It

Cybercrime is illegal activity where computers, networks, or digital information are the target, the tool, or both. Learning the patterns helps people protect themselves and report problems promptly.

## Common categories

- **Account compromise:** someone gains access to an account without permission.
- **Fraud and impersonation:** a criminal pretends to be a trusted person or organization to obtain money or information.
- **Data theft:** private records are copied or exposed without authorization.
- **Service disruption:** systems are made unavailable or unreliable.
- **Malware incidents:** unwanted software steals information, damages files, or gives an attacker control.
- **Extortion:** a criminal threatens to publish or destroy data unless demands are met.
- **Insider misuse:** someone with legitimate access uses it outside their approved duties.

One event can fit multiple categories. For example, an impersonation message can lead to account compromise and financial fraud.

## Warning signs

Look for unexpected urgency, unusual payment instructions, requests to bypass normal approvals, unfamiliar sign-in alerts, new account recovery settings, files renamed unexpectedly, or a service behaving differently. A single warning sign does not prove a crime, so verify facts before accusing a person.

## What to do if you suspect an incident

1. Stop interacting with the suspicious message or request.
2. Use a known-good device and a separate trusted contact method to verify the request.
3. Report it to the organization's security or support contact.
4. Preserve relevant messages, timestamps, and account alerts. Do not forward sensitive data broadly.
5. Follow the incident handler's instructions. Do not delete evidence or confront a suspected actor.
6. If money or identity documents are involved, contact the relevant bank or official support channel promptly.

For a personal account, use its official recovery flow from a trusted device, change the password to a unique one, revoke unknown sessions, and enable multifactor authentication.

## Prevention by role

- **Individuals:** verify unusual requests, secure accounts, update devices, and keep backups.
- **Organizations:** separate duties, review access, train staff, monitor logs, and rehearse response plans.
- **Developers:** validate input, use secure authentication libraries, protect secrets, and review dependencies.

## Solved exercises

1. **A caller asks an employee to change supplier bank details immediately. What pattern is this?** Possible impersonation and payment fraud. Verify through the normal independent approval process.
2. **A new sign-in alert appears from an unfamiliar device. What should the account owner do?** Use the trusted account recovery path, secure the password, revoke unknown sessions, and report it.
3. **Should suspicious evidence be deleted to stop worrying?** No. Preserve it and report through the proper channel.
4. **Does one unusual event prove who committed a crime?** No. Preserve facts and let authorized investigators determine what happened.

## Solved coding challenge: triage a report queue

This local example labels reports for a human review queue. It does not investigate accounts or contact anyone.

```python
reports = [
    {"id": "R-104", "signal": "unknown_sign_in", "severity": "high"},
    {"id": "R-105", "signal": "suspicious_payment_request", "severity": "high"},
    {"id": "R-106", "signal": "unexpected_attachment", "severity": "medium"},
]

for report in reports:
    action = "urgent human review" if report["severity"] == "high" else "standard review"
    print(f"{report['id']}: {report['signal']} -> {action}")
```

The two high-severity reports are routed for urgent human review. This is only a queueing aid; trained responders should validate context and follow policy.

## Check your understanding

Cybercrime can target people, money, services, or data. Recognize suspicious behavior, verify through a trusted channel, preserve useful evidence, and report it without attempting retaliation or unauthorized investigation.

## References

- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework); [CISA cybersecurity resources](https://www.cisa.gov/cybersecurity)
