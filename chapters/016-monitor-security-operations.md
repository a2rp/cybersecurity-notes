# Chapter 016 - Monitor Security Operations

Security operations help an organization detect, investigate, and respond to security events. A security operations center may include analysts, engineers, incident responders, and threat intelligence specialists.

## Events, alerts, and incidents

- An **event** is an observable activity, such as a sign-in or configuration change.
- An **alert** is a rule or analytic that identifies activity for review.
- An **incident** is a confirmed or suspected event that requires coordinated response.

Many alerts are benign. Analysts gather context before deciding whether an event is an incident.

## Useful telemetry

Common sources include identity sign-in records, endpoint security events, application logs, firewall decisions, cloud audit trails, and network flow summaries. Logs should have reliable timestamps, controlled access, retention rules, and protection from unauthorized changes.

Collect only what the organization needs. Avoid recording passwords, session tokens, or unnecessary personal information. Keep log access limited and auditable.

## Triage an alert

1. Confirm the alert source and timestamp.
2. Identify the affected account, device, service, and owner.
3. Compare with expected activity and recent approved changes.
4. Determine what evidence is available and preserve it safely.
5. Set priority using impact, confidence, and urgency.
6. Escalate according to the response plan and record decisions.

## Use a SIEM and playbooks carefully

A security information and event management platform can collect and correlate records across sources. A detection rule should have a clear purpose, tested logic, an owner, and instructions for handling matches. A playbook gives analysts repeatable steps, but it should allow judgment when a case differs from the expected pattern.

## Solved exercises

1. **Is every alert an incident?** No. Alerts need triage and context.
2. **Why synchronize system clocks?** Accurate timestamps help analysts correlate events across devices.
3. **Should a log store a user's password for debugging?** No. Secrets should not be recorded in logs.
4. **What should happen when an alert matches an approved maintenance window?** Verify the change record and context, document the result, and close or escalate according to procedure.

## Solved coding challenge: summarize fictional sign-in records

Count failed sign-ins by account in a small mock dataset and flag accounts with three or more failures. This example uses no real account data and accesses no service.

```python
from collections import Counter

events = [
    {"account": "learner-a", "result": "failure"},
    {"account": "learner-b", "result": "success"},
    {"account": "learner-a", "result": "failure"},
    {"account": "learner-a", "result": "failure"},
]

failures = Counter(
    event["account"] for event in events if event["result"] == "failure"
)

for account, count in failures.items():
    if count >= 3:
        print(f"review {account}: {count} failed sign-ins")
```

The mock account `learner-a` is flagged with three failures. A threshold alert is only a lead for investigation; it does not prove malicious activity.

## Check your understanding

Security operations turn telemetry into prioritized human decisions. Maintain trustworthy logs, minimize sensitive collection, tune alerts, and follow playbooks while checking each event's context.

## References

- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework); [CISA cybersecurity resources](https://www.cisa.gov/cybersecurity)
