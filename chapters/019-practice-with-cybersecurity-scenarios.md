# Chapter 019 - Practice with Cybersecurity Scenarios

These scenarios test judgment, not just terminology. Pick a response before reading the solution.

## Solved scenario quiz

1. **A manager sends an unexpected request to buy gift cards and keep it secret. What do you do?**
   **Solution:** Do not pay or reply with sensitive information. Verify the request using a known contact method and report it through the organization's process.

2. **A developer finds a secret key committed to a shared repository. What is the priority?**
   **Solution:** Notify the responsible owner, revoke or rotate the exposed key through the approved process, assess its use, and remove the secret from future exposure. Deleting the visible line alone does not invalidate the key.

3. **A guest device can reach an internal payroll system. What principle may be missing?**
   **Solution:** Network segmentation and least privilege. The owner should review and restrict the path.

4. **A web page shows another customer's record after changing an identifier. What should the developer review?**
   **Solution:** Server-side authorization for every record and operation, then report and remediate the issue using the organization's process.

5. **A user receives an unexpected multifactor approval prompt. What should they do?**
   **Solution:** Deny it, do not share codes, and report the prompt. If repeated, use the official account security flow from a trusted device.

6. **A backup job reports success, but no restore has been tested. Is recovery assured?**
   **Solution:** No. Perform a controlled restoration test and verify the recovered data and recovery time.

7. **A classmate asks you to scan a school server for practice. What must be confirmed?**
   **Solution:** Explicit written permission from the system owner, exact scope, approved methods and timing, and stop conditions. Without that, do not scan it.

8. **An alert fires during approved maintenance. Can it be closed immediately?**
   **Solution:** First compare the alert with the change record, time, asset, and expected behavior. Document the evidence and close or escalate according to procedure.

9. **A suspicious attachment has been opened. Should it be forwarded to all coworkers as a warning?**
   **Solution:** No. Report it through the approved channel and follow responder instructions. Broad forwarding may expose more people.

10. **A firewall allows all outbound traffic because an application stopped working. What is a safer response?**
    **Solution:** Revert or contain the broad change through the change process, identify the documented application requirement, and create the narrowest approved rule.

## Solved coding challenge: choose a safe first action

Create a small decision aid from fictional scenarios. It offers a starting action, not an automatic incident decision.

```python
first_actions = {
    "unexpected_mfa_prompt": "deny the prompt and report it",
    "exposed_secret": "notify the owner and rotate the secret",
    "unknown_network_service": "verify with the asset owner",
    "unknown": "preserve facts and contact the security team",
}

scenarios = ["unexpected_mfa_prompt", "exposed_secret", "unknown"]

for scenario in scenarios:
    print(f"{scenario}: {first_actions.get(scenario, first_actions['unknown'])}")
```

The first two scenarios produce their specific action; the unknown case uses the cautious fallback. A real incident still requires human judgment and the organization's response plan.

## Check your understanding

Good security decisions preserve evidence, verify identity and scope, limit unnecessary access, and use approved escalation paths. Avoid improvising tests or sharing sensitive material widely.

## References

- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework); [CISA cybersecurity resources](https://www.cisa.gov/cybersecurity)
