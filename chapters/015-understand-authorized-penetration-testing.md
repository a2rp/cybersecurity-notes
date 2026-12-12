# Chapter 015 - Understand Authorized Penetration Testing

Penetration testing is a time-bounded security assessment performed with explicit authorization. Its purpose is to find and explain weaknesses so the system owner can reduce risk.

## Authorization and rules of engagement

Before testing, document:

- the organization and person authorizing the work;
- exact systems and addresses in scope;
- permitted dates, times, methods, and test accounts;
- prohibited systems and actions;
- data handling, evidence retention, and reporting rules;
- emergency contacts, stop conditions, and rollback responsibilities.

Permission for one system does not automatically include a related vendor, cloud service, employee account, or adjacent network. Stop if scope is unclear or a test could affect safety or availability.

## A responsible assessment cycle

1. **Plan:** agree on objectives, scope, authorization, and safety limits.
2. **Understand:** review architecture, known assets, and business context.
3. **Assess:** perform only the approved checks using the least disruptive approach.
4. **Validate carefully:** confirm a finding without accessing unnecessary data or causing harm.
5. **Report:** describe impact, evidence, affected assets, and a practical remediation.
6. **Retest:** verify the fix only under the agreed authorization.

This chapter explains the process, not attack commands or exploitation steps.

## Write useful findings

A finding should include a clear title, severity and reasoning, affected asset, business impact, minimal evidence, recommended fix, owner, and status. Avoid including secrets or personal data in reports. Explain uncertainty and distinguish a confirmed issue from a hypothesis.

## Work within professional boundaries

Do not exceed scope, copy data without need, create persistence, disrupt availability, conceal activity, or continue after authorization ends. Protect test credentials and evidence. Report unexpected access immediately and follow the stop procedure.

## Solved exercises

1. **Does approval to test one host include the whole company network?** No. The written scope must explicitly include every target.
2. **What should a tester do if an unexpected sensitive record appears?** Stop the relevant action, avoid copying it, preserve only the minimum necessary evidence, and notify the designated contact.
3. **Why include a stop condition?** It tells the tester when to halt to protect people, service availability, or data.
4. **What makes a report actionable?** Clear impact, affected assets, concise evidence, and a practical remediation owner or recommendation.

## Solved coding challenge: check a proposed address against scope

This local script checks whether fictional documentation addresses belong to an explicitly approved example network. It does not contact those addresses.

```python
from ipaddress import ip_address, ip_network

approved_scope = ip_network("192.0.2.0/28")
proposed = ["192.0.2.5", "192.0.2.25"]

for value in proposed:
    address = ip_address(value)
    status = "within written scope" if address in approved_scope else "out of scope"
    print(f"{address}: {status}")
```

The first address is within the example range and the second is out of scope. A programmatic match is not authorization by itself. Human approval and the complete rules of engagement are still required.

## Check your understanding

Penetration testing is legitimate only when it is authorized and bounded. Agree on scope and stop conditions before work, minimize impact and data access, and provide a clear report that helps the owner fix and verify issues.

## References

- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework); [CISA cybersecurity resources](https://www.cisa.gov/cybersecurity)
