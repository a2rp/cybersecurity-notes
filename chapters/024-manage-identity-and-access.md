# Chapter 024 - Manage Identity and Access

Identity and access management is the set of decisions and processes that make sure the right person or service gets the right access for the right reason and for only as long as it is needed.

Passwords are one part of the subject. A complete access process also covers identity proof, permission decisions, account changes, privileged work, and regular review.

## Four questions of access

For each request, ask:

1. **Who or what is requesting access?** Identify the person, device, application, or service account.
2. **How was the identity verified?** Use appropriate authentication, such as a password plus a second factor.
3. **What is the requester allowed to do?** Check authorization for the specific action and resource.
4. **When should the access end or be reviewed?** Access should match a current purpose and have an owner.

**Authentication** establishes or verifies an identity. **Authorization** decides what that identity may do. A successful sign-in does not mean that every action is allowed.

## Use least privilege and separation of duties

**Least privilege** means giving an identity only the permissions needed for its assigned task. If a staff member needs to view invoices, they may not need permission to change payment settings or create new administrator accounts.

**Separation of duties** divides sensitive actions so one person cannot easily complete an entire high-impact process alone. For example, one employee can prepare a payment change and another can approve it.

These principles reduce accidental damage and limit what an attacker can do after compromising an account. Review exceptions because temporary extra access often becomes permanent if nobody removes it.

## Authentication factors

Authentication factors are commonly grouped as:

- **Something you know:** a password or passphrase.
- **Something you have:** a hardware security key or an approved authenticator device.
- **Something you are:** a biometric characteristic, such as a fingerprint.

Multifactor authentication uses two or more different factor types. Two passwords are still one factor type. Use stronger phishing-resistant methods for sensitive accounts when the service supports them, and provide a secure recovery process so an attacker cannot bypass the stronger sign-in method through account recovery.

## Choose an access model

- **Role-based access control:** permissions are grouped into job roles, such as viewer, editor, and administrator. Assign people to roles rather than building every person's permissions from scratch.
- **Attribute-based access control:** a decision uses attributes such as team, data sensitivity, device status, location, or time. This can express detailed rules but needs careful design and testing.
- **Owner-approved access:** a resource owner approves access to a specific folder, project, or record. This can be useful for collaboration but needs periodic review.

No model removes the need to test access. A user interface that hides a button is not an authorization control. The service must enforce permission checks when a request reaches the protected resource.

## Manage the identity lifecycle

Access changes as people join, change roles, take temporary assignments, and leave. Use a consistent lifecycle:

1. **Join:** verify the request and identity, assign an accountable manager, and grant only approved role access.
2. **Change:** update permissions when responsibilities change. Remove access that is no longer needed before adding new access.
3. **Temporary access:** state the business reason, approver, expiration time, and review owner.
4. **Leave:** disable or remove access promptly, revoke active sessions and tokens where applicable, recover organization-owned devices, and transfer ownership of work data.
5. **Review:** managers and resource owners confirm that access remains appropriate at planned intervals and after important changes.

Shared accounts make it difficult to know who performed an action. Prefer individual identities and use approved emergency accounts only with limited access, protected credentials, logging, and after-use review.

## Single sign-on and identity federation

**Single sign-on (SSO)** lets a user authenticate with a central identity service and access multiple connected applications. It can improve consistency and reduce password reuse. It also makes the central identity service especially important to protect.

**Federation** lets separate organizations or services accept identity assertions from a trusted identity provider. Define which identities are trusted, which attributes are shared, and which applications accept the assertion. Review access at both the identity provider and the target service.

SSO does not automatically give a user access to every connected application. Each application still needs its own authorization rules, and access should be removed from both central groups and direct application assignments.

## Protect privileged access

Administrator and other high-impact accounts deserve stronger controls because they can change systems, access sensitive data, or create new accounts.

- Keep routine browsing and email separate from administrative work.
- Use individual administrator identities rather than shared credentials.
- Grant elevated privileges only when needed and remove them afterward when possible.
- Require strong authentication and log sensitive actions.
- Review emergency access after use.
- Protect service accounts and automation credentials as carefully as human accounts.

A service account should have a named technical owner, a clear purpose, limited permissions, protected secrets, and a plan to rotate credentials. Do not embed long-lived secrets in source files or share them in chat.

## Access review checklist

For each person or service account, confirm:

- Is the identity still active and owned by someone?
- Does the business purpose still exist?
- Are the permissions narrower than or equal to what the task needs?
- Are privileged permissions separately justified and protected?
- Are temporary permissions expired?
- Can the activity be traced to an individual or service identity?
- Is there a documented recovery and revocation process?

Record the review result and the action owner. A review is not complete when it only says "checked". It should document whether access was retained, changed, or removed.

## Solved exercises

1. **A signed-in employee can view a record but should not edit it. Which control is missing if the edit succeeds?** Authorization enforcement for the edit action is missing or incorrect.
2. **Does using a password and a second password count as multifactor authentication?** No. Both are knowledge factors. MFA uses different factor types.
3. **A contractor needs administrator access for one afternoon. What should the request include?** A business reason, named approver, limited scope, expiration time, and owner responsible for confirming removal.
4. **Why are individual administrator accounts better than a shared admin login?** They support accountability, separate credentials, and targeted revocation. Shared accounts make it difficult to attribute actions.
5. **A user leaves, but their direct application account was not connected to the central identity service. What lesson does this show?** Offboarding must include a complete inventory of direct, federated, privileged, and service access, not only central sign-in groups.

## Solved coding challenge: check a fictional access request

The example below checks a small mock permission list. It demonstrates a simple allow-or-deny decision and does not connect to accounts or systems.

```python
permissions = {
    "maya": {"orders:read", "orders:refund"},
    "lee": {"orders:read"},
}

requests = [
    {"user": "maya", "action": "orders:refund"},
    {"user": "lee", "action": "orders:refund"},
    {"user": "lee", "action": "orders:read"},
]

for request in requests:
    allowed_actions = permissions.get(request["user"], set())
    decision = "allow" if request["action"] in allowed_actions else "deny"
    print(f"{request['user']} requests {request['action']}: {decision}")
```

The results are allow for Maya's refund, deny for Lee's refund, and allow for Lee's order view. A real system must enforce checks on the protected resource, handle identity lifecycle, log sensitive decisions, and test every relevant role and action.

## Check your understanding

Identity management covers authentication, authorization, lifecycle, and review. Grant access for a defined purpose, keep permissions small, protect privileged identities, and remove access when the purpose ends. SSO can simplify sign-in, but every application still needs correct authorization.

## References

- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework); [CISA cybersecurity resources](https://www.cisa.gov/cybersecurity)
