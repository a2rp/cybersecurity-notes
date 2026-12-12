# Chapter 018 - Review with a Cybersecurity Exam

Use this chapter to review key ideas from the learning path. Try each question first, then check the answer and explanation.

## Solved exam questions

1. **Which goal of the CIA triad focuses on keeping information correct?**
   **Answer:** Integrity. Authorization, change review, and audit records help preserve it.

2. **A person is signed in but cannot view a record they do not own. Which control is working?**
   **Answer:** Authorization. Authentication established the identity; authorization checked the requested action.

3. **Why should a database query use parameters for user-provided values?**
   **Answer:** Parameters keep values separate from query structure and reduce injection risk.

4. **A public server exposes a service with no business owner. What is a sensible next step?**
   **Answer:** Verify the asset and service with its owner, determine whether it is required, then restrict or remove it through an approved change process.

5. **What is one benefit of multifactor authentication?**
   **Answer:** A stolen password alone may not be enough to access the account.

6. **Does a firewall make insecure application code safe?**
   **Answer:** No. Firewalls reduce network exposure, while application controls must still protect data and operations.

7. **What should a learner do before testing a network?**
   **Answer:** Obtain explicit written authorization and confirm exact scope, timing, methods, contacts, and stop conditions.

8. **Why are backups tested?**
   **Answer:** A backup is useful only if data can be restored correctly and within the required recovery time.

9. **What should happen when an incident is suspected?**
   **Answer:** Report through the approved channel, preserve relevant facts, and follow the response lead's instructions.

10. **Does a suspicious log entry prove who caused an event?**
    **Answer:** No. It is a signal that needs validation and context; attribution requires evidence and an authorized investigation.

## Solved coding challenge: score a knowledge check

Use a local answer key to score a short fictional quiz. No personal data is collected.

```python
answer_key = {"1": "integrity", "2": "authorization", "3": "parameters", "4": "written scope"}
answers = {"1": "integrity", "2": "authorization", "3": "parameters", "4": "written scope"}

score = sum(answers.get(number, "").strip().lower() == expected
            for number, expected in answer_key.items())
print(f"Score: {score}/{len(answer_key)}")
```

The sample answers all four questions correctly, so the output is `Score: 4/4`. Change one value to see the score decrease.

## Readiness checklist

- I can explain confidentiality, integrity, and availability.
- I can distinguish authentication from authorization.
- I know why services should be limited and networks segmented.
- I can describe safe input handling and password practices.
- I know to get written approval before testing systems.
- I know the basic steps for reporting and responding to an incident.

If one item is unclear, revisit its chapter and write a short example in your own words.

## References

- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework); [CISA cybersecurity resources](https://www.cisa.gov/cybersecurity)
