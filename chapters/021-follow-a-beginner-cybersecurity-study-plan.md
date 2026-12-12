# Chapter 021 - Follow a Beginner Cybersecurity Study Plan

Use this plan to study steadily without rushing into tools. A useful session has three parts: learn a concept, explain it in your own words, and apply it to a fictional or isolated practice scenario.

## Four-week learning plan

| Week | Chapters | Practice focus |
| --- | --- | --- |
| 1 | 001-005 | Security vocabulary, risk, cybercrime awareness, and network basics |
| 2 | 006-010 | Network layers, transport, firewalls, web applications, and safe asset inventory |
| 3 | 011-015 | Attack patterns, application defenses, Wi-Fi, passwords, and authorized testing |
| 4 | 016-021 | Monitoring, response, solved reviews, syllabus recap, and final revision |

## Repeatable daily session

1. **Read for 15 minutes.** Mark unfamiliar terms.
2. **Write a short summary for 10 minutes.** Explain the idea without copying the wording.
3. **Practice for 15 minutes.** Use the chapter's fictional exercise or local coding challenge.
4. **Review for 5 minutes.** Note one question to revisit.

If a topic is difficult, repeat the chapter the next day instead of moving on quickly. Do not test external networks or accounts as a study activity.

## Weekly checkpoints

- **End of week 1:** explain CIA, asset, threat, vulnerability, risk, and a basic network path.
- **End of week 2:** distinguish layers and ports, explain least-privilege firewall rules, and describe web request flow.
- **End of week 3:** match risks with defensive controls and state the authorization needed before an assessment.
- **End of week 4:** walk through alert triage and incident response, then answer the review scenarios without looking at solutions.

## Keep a practical learning journal

For each practice, record the date, concept, fictional scenario, your decision, and what you learned. Do not store real passwords, personal records, secrets, or sensitive system details in a study journal.

## Solved exercises

1. **If you have 35 minutes, how might you divide a session using this plan?** 15 minutes reading, 10 minutes summarizing, 5 minutes practice, and 5 minutes review.
2. **What should you do if you cannot explain a topic after reading it once?** Repeat the chapter, write a simpler explanation, and practice with a fictional example.
3. **Is scanning a public host an acceptable study activity?** No. Use an isolated lab or obtain explicit written authorization for an exact scope.
4. **What should not go into a learning journal?** Real credentials, secrets, personal records, or sensitive system information.

## Solved coding challenge: print a weekly checklist

Use a local dictionary to display the chapters assigned for each week.

```python
plan = {
    "Week 1": "Chapters 001-005: principles and networking basics",
    "Week 2": "Chapters 006-010: layers, controls, and safe inventory",
    "Week 3": "Chapters 011-015: defensive topics and authorized testing",
    "Week 4": "Chapters 016-021: operations, response, and review",
}

for week, focus in plan.items():
    print(f"[ ] {week} - {focus}")
```

The program prints a four-week checklist. Mark a week complete only after reviewing its chapters and completing the practice tasks.

## Check your understanding

Consistency matters more than speed. Study concepts, practice with fictional examples, review your own explanations, and keep all hands-on security work inside an authorized and isolated scope.

## References

- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework); [CISA cybersecurity resources](https://www.cisa.gov/cybersecurity)
