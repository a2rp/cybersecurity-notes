# Chapter 034 - Design Secure Architecture and Zero Trust

Security architecture is the way a system's parts, data flows, identities, and safeguards fit together. Good architecture makes secure behavior easier to maintain and limits the harm when a component fails.

Zero trust is an approach to access decisions. It does not mean trusting nothing or buying a single product. It means access should be explicitly checked, limited to a purpose, and reconsidered as context changes rather than granted simply because a user or device is inside a network.

## Begin with a system map

Before selecting controls, draw a simple view of:

- Users, administrators, and service identities.
- Applications, devices, databases, and external providers.
- Sensitive information and where it is stored or processed.
- Data flows between components.
- Trust boundaries where control or ownership changes.
- Entry points, administrative paths, and recovery dependencies.

Use the map to ask what happens if a user account is compromised, a provider is unavailable, a device is lost, or an application accepts an unauthorized request.

## Core zero-trust ideas

- **Verify explicitly:** use available identity, device, resource, and context information to make an access decision.
- **Use least privilege:** grant only the access required for the task and limit its duration where possible.
- **Assume a breach may occur:** design to detect misuse and contain its effects instead of relying on one network boundary.
- **Reevaluate access:** access can change when a device becomes unhealthy, a role changes, a session is unusual, or a request is sensitive.
- **Protect and observe important resources:** apply controls near the data or service and record meaningful access decisions.

These ideas complement firewalls, network segmentation, endpoint security, and secure application design. They do not replace them.

## Make access decisions at the resource

For an access request, a system can consider:

- The authenticated user or service identity.
- The requested resource and action.
- Whether the identity has a current business purpose.
- Device security status and authentication strength.
- The sensitivity of the information.
- The time, location, or session context when relevant.
- Whether additional approval is required.

A policy should fail safely when required information is missing. Avoid a rule that grants access because a value is absent or a check cannot be completed.

## Use defense in depth and segmentation

**Defense in depth** means using complementary safeguards so one failure does not expose everything. A sensitive database might require strong identity checks, narrow application permissions, network restrictions, encryption, monitoring, and tested backups.

**Segmentation** limits communication paths between systems. Separate public services, user devices, administration, and sensitive data stores according to their needs. Permit only necessary paths and review them when services change.

Segmentation is not proof that a request is safe. A compromised device inside a permitted zone still needs identity checks, authorization, monitoring, and limited permissions.

## Plan an incremental transition

Do not try to redesign every access rule at once. A practical sequence is:

1. Inventory important identities, devices, applications, and data.
2. Identify high-impact access paths and shared accounts.
3. Strengthen identity protections and remove unnecessary access.
4. Add device and session checks for important services where support exists.
5. Limit network paths to critical resources.
6. Improve logs and alerting for sensitive access.
7. Test changes with users and service owners before broad enforcement.
8. Review exceptions, failures, and user impact, then adjust the policy.

Keep an emergency access path that is protected, monitored, and tested. A security design that blocks legitimate recovery may create operational risk.

## Avoid common misunderstandings

- Zero trust does not mean that every user is malicious.
- A VPN alone does not create zero trust.
- A private network does not prove that an identity or device is safe.
- Rechecking every request does not mean adding unnecessary prompts to every action. Apply controls proportionate to risk and usability.
- A product label does not prove that a design follows the principles. Review actual identities, resources, policies, logs, and recovery paths.

## Solved exercises

1. **A user is on the office network. Should that fact alone grant access to sensitive records?** No. Verify the identity, purpose, permissions, and relevant device or session conditions.
2. **Does zero trust mean removing all firewalls?** No. Firewalls and segmentation remain useful controls, but network location alone should not be the sole basis for trust.
3. **Why test an access-policy change with service owners before enforcing it broadly?** The change may block required work or recovery. Testing helps find incorrect assumptions and prevents avoidable outages.
4. **An access decision service is unavailable. Should the application automatically allow access?** No. For sensitive actions, a missing required check should fail safely or use a specifically designed and monitored emergency process.
5. **How does defense in depth help if an account is compromised?** Other safeguards, such as limited permissions, resource-level checks, network restrictions, and monitoring, may contain the damage and support detection.

## Solved coding challenge: evaluate mock access context

The example evaluates fictional requests using a few explicit conditions. It is a teaching model, not a production authorization system.

```python
def decide_access(request):
    if not request["authenticated"]:
        return "deny"
    if not request["device_managed"]:
        return "deny"
    if request["resource_sensitivity"] == "restricted" and not request["mfa"]:
        return "deny"
    if request["action"] not in request["allowed_actions"]:
        return "deny"
    return "allow"

requests = [
    {"authenticated": True, "device_managed": True, "resource_sensitivity": "internal", "mfa": False, "action": "read", "allowed_actions": {"read"}},
    {"authenticated": True, "device_managed": False, "resource_sensitivity": "internal", "mfa": True, "action": "read", "allowed_actions": {"read"}},
    {"authenticated": True, "device_managed": True, "resource_sensitivity": "restricted", "mfa": False, "action": "export", "allowed_actions": {"read", "export"}},
]

for number, request in enumerate(requests, start=1):
    print(f"request {number}: {decide_access(request)}")
```

The decisions are allow, deny, and deny. A real policy needs carefully defined identity and device signals, reliable failure behavior, privacy protections, audit records, exception handling, and tests for both permitted and denied cases.

## Check your understanding

Secure architecture maps identities, systems, data, flows, and trust boundaries before controls are chosen. Zero-trust principles verify access explicitly, limit permissions, and assume safeguards can fail. Apply them alongside segmentation, endpoint protection, application checks, monitoring, and recovery planning.

## References

- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework); [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/); [NIST Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final)
