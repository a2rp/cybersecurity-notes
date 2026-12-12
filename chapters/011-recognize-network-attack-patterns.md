# Chapter 011 - Recognize Network Attack Patterns

Network attacks aim to intercept, alter, disrupt, or gain unauthorized access to communication or connected systems. Learning the broad patterns helps defenders select controls and notice warning signs.

## Common patterns

- **Eavesdropping:** an unauthorized party observes communication. Encryption and secure network design reduce exposure.
- **Spoofing:** traffic or identity information is falsified to appear trusted. Authentication and validation help detect or limit it.
- **Man-in-the-middle:** an actor positions themselves between communicating parties to observe or alter traffic. Certificate validation and protected networks help reduce risk.
- **Denial of service:** a service is overwhelmed or its resources are exhausted. Capacity planning, filtering, rate controls, and provider support may help.
- **Credential misuse:** stolen or reused credentials are used to access systems. Unique passwords, multifactor authentication, and sign-in monitoring reduce risk.
- **Lateral movement:** after a foothold, an intruder attempts to reach other systems. Segmentation, least privilege, and monitoring limit spread.
- **Malware communication:** compromised software communicates with external systems. Endpoint protection, egress controls, and incident response can help.

These are categories, not procedures. This chapter does not explain how to carry out attacks.

## Defense in layers

Use secure protocols, multifactor authentication, network segmentation, timely updates, endpoint monitoring, protected backups, and clear incident ownership. No single control catches every event. Logging should be protected from alteration and should avoid unnecessary sensitive content.

## Signs defenders may investigate

Examples include unusual connection volume, unexpected outbound traffic, repeated failed sign-ins, new services without an owner, unexpected changes to network rules, or a sudden loss of service. Correlate multiple signals and verify them with system owners before deciding what occurred.

## Solved exercises

1. **Which control helps limit lateral movement?** Network segmentation combined with least-privilege access.
2. **Does encryption stop a denial-of-service event?** No. It protects confidentiality and integrity in transit, but does not ensure service capacity.
3. **Name a control for credential misuse.** Unique passwords with multifactor authentication and sign-in monitoring.
4. **Does one unusual log entry prove an attack?** No. It is a signal to validate and investigate in context.

## Solved coding challenge: map threats to defensive controls

This local study script recommends a review topic from a fictional event label. It does not inspect traffic or systems.

```python
controls = {
    "credential_misuse": ["multifactor authentication", "session review"],
    "unexpected_outbound": ["egress policy review", "endpoint investigation"],
    "service_disruption": ["availability monitoring", "recovery plan"],
}

events = ["credential_misuse", "unexpected_outbound", "unknown_event"]

for event in events:
    response = controls.get(event, ["preserve evidence", "ask the security owner"])
    print(f"{event}: {', '.join(response)}")
```

The first two events map to relevant defensive checks. The unknown event receives a cautious fallback rather than a guessed diagnosis.

## Check your understanding

Recognize network attack patterns at a conceptual level, then connect them to prevention, detection, and recovery. Investigate signals with context and use authorized response procedures.

## References

- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework); [CISA cybersecurity resources](https://www.cisa.gov/cybersecurity)
