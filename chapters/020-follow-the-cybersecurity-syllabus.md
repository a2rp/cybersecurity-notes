# Chapter 020 - Follow the Cybersecurity Syllabus

This syllabus organizes the course from core ideas to practical defensive work. The chapters use original titles and include solved practice so learners can review concepts as they go.

## Course stages

| Stage | Chapters | What you learn |
| --- | --- | --- |
| Orientation and risk | 001-004 | Security goals, cybercrime, financial impact, and safe understanding of hidden services |
| Network foundations | 005-008 | Network components, layers, transport, ports, and firewall controls |
| Application and exposure | 009-013 | Web application fundamentals, asset mapping, attack patterns, application defense, and Wi-Fi protection |
| Identity and assessment | 014-015 | Password and account protection, plus authorized assessment boundaries |
| Operations and response | 016-017 | Security monitoring, alert triage, evidence care, and incident response |
| Review and planning | 018-021 | Exam review, scenario practice, this syllabus, and a study schedule |

## Learning outcomes

After studying the course, a learner should be able to:

- explain confidentiality, integrity, availability, assets, threats, vulnerabilities, and risk;
- describe basic network addressing, layers, transport protocols, and firewall purpose;
- distinguish authentication from authorization and explain safe web input handling;
- identify common network, application, wireless, and account security risks at a high level;
- apply safe personal account practices and describe defensive controls;
- explain why assessment requires explicit authorization and bounded scope;
- triage a fictional alert, preserve facts, and describe a basic incident response lifecycle;
- choose a safe next step in common security scenarios.

## What the course does not certify

Reading these notes does not make someone a security professional, authorize testing, or replace hands-on supervised practice. The course does not provide instructions for attacking real systems. Apply all practical testing only to systems you own or have explicit written permission to assess.

## Suggested assessment

Use the solved questions in chapters 018 and 019 as revision. For each answer, explain why the other plausible choices would be unsafe or incomplete. Build a personal glossary, then draw a simple diagram showing a device, network boundary, application, identity check, and logging point.

## Solved exercises

1. **Which stage introduces firewalls?** Network foundations, chapters 005-008.
2. **Where are account and password habits taught?** Chapter 014.
3. **Which chapters cover monitoring and incident handling?** Chapters 016 and 017.
4. **Does this course grant permission to test public systems?** No. Testing still requires explicit authorization and scope.

## Solved coding challenge: track a study checklist

Use a local list of syllabus areas and mark which ones have been reviewed. This script stores no personal information and performs no security testing.

```python
topics = {
    "risk basics": True,
    "network foundations": True,
    "web security": False,
    "incident response": False,
}

for topic, completed in topics.items():
    status = "reviewed" if completed else "still to study"
    print(f"{topic}: {status}")

completed_count = sum(topics.values())
print(f"Progress: {completed_count}/{len(topics)}")
```

The sample reports two reviewed topics out of four. Change each value as you study; the result is a personal reminder, not a graded certification.

## Check your understanding

The syllabus starts with principles and infrastructure, then applies them to applications, identity, monitoring, and response. Use the outcomes to find gaps and the review chapters to practice safe decision-making.

## References

- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework); [CISA cybersecurity resources](https://www.cisa.gov/cybersecurity)
