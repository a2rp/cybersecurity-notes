# Chapter 027 - Build Software Securely

Secure software development builds security into planning, design, coding, testing, release, and maintenance. Adding a final security check at the end is not enough because unsafe design choices can be difficult to repair after a system is built.

These practices apply to websites, mobile applications, desktop software, automation, and internal tools. The goal is to reduce avoidable weaknesses and make remaining risks visible.

## Start with security requirements

Security requirements describe the protection a feature needs. Make them specific enough to test.

Examples:

- A user may view only records they are authorized to access.
- Administrative actions require stronger authentication and are recorded.
- Sensitive information is not written to ordinary application logs.
- Uploaded files are limited by type and size and are stored outside executable paths.
- Secrets are retrieved from an approved secret store rather than embedded in code.

Also consider privacy, accessibility, service availability, recovery, and the impact of a failure. Security should fit the system's users and purpose.

## Threat modeling for beginners

Threat modeling is a structured way to ask how a design might fail or be misused before release. It is not a prediction that every threat will happen.

Use a simple process:

1. **Describe the system:** identify users, data, components, and services.
2. **Draw data flows:** show where information enters, moves, is stored, and leaves.
3. **Identify trust boundaries:** mark where data crosses between users, applications, networks, or organizations.
4. **Ask what could go wrong:** consider unauthorized access, tampering, data exposure, interruption, and misuse.
5. **Choose safeguards:** apply controls to the relevant components and flows.
6. **Record assumptions and owners:** note what remains uncertain and who will review it.

Example: an online grade portal accepts a student ID from the browser. A design review should ask whether the server checks that the signed-in student is allowed to see the requested record. Hiding another student's ID in the interface is not an authorization control.

## Secure design habits

- Treat all input from users, files, APIs, and external services as untrusted until validated.
- Enforce authorization on the server or trusted service for every protected action.
- Use established authentication and cryptographic libraries.
- Minimize the sensitive data collected, stored, and logged.
- Default to the least access needed.
- Fail safely and avoid revealing secrets in error messages.
- Separate development, testing, and production data and credentials.
- Provide safe logging, monitoring, backup, and recovery paths.

## Safer coding and review

Code review should check correctness and security. Reviewers can ask:

- Does this change handle invalid and unexpected input?
- Can a user access another user's object by changing an identifier?
- Are permissions checked at the point of use?
- Are errors handled without disclosing credentials or internal details?
- Are secrets absent from code, test fixtures, and logs?
- Are changes covered by tests for allowed and denied cases?
- Did the change add a dependency or expand the exposed service surface?

Automated tools can find certain patterns, but they do not understand every business rule. Review findings and verify them rather than assuming a clean scan proves the code is secure.

## Protect dependencies and the software supply chain

Modern applications rely on libraries, build tools, package registries, hosted services, and release systems. A vulnerability or compromise in one dependency can affect many projects.

- Keep an inventory of direct and important indirect dependencies.
- Prefer maintained dependencies from approved sources.
- Pin or otherwise control versions according to the project process.
- Review update notes and test upgrades before release when practical.
- Remove unused packages and tools.
- Monitor for security notices and assign an owner to act on them.
- Protect source control, build systems, signing keys, and release credentials.
- Keep a record of what source and dependencies produced each release.

Do not copy a package into a project just because its name looks familiar. Verify the intended package and source through approved organizational processes.

## Keep secrets out of source code

Secrets include passwords, access tokens, private keys, and signing credentials. A secret committed to a repository may remain in its history even after the visible line is deleted.

Use an approved secret-management system and give each application only the credentials it needs. If a secret is exposed, revoke or rotate it promptly, check its use, and follow the incident process. Removing the file alone is not enough.

## Test security behavior

Useful security tests cover both allowed and denied behavior. For a record-access feature, test that:

- The owner can read their record.
- Another ordinary user cannot read it.
- An unauthenticated user cannot read it.
- A user without edit permission cannot change it.
- Invalid identifiers produce a safe response.

Test in isolated environments with fictional data. Do not run security tests against production or third-party services without explicit authorization and a defined scope.

## Release and maintain securely

Before a release, review significant risks, test results, dependencies, configuration, secret handling, rollback plans, and monitoring. Assign an owner for unresolved issues and document approved exceptions with a review date.

After release, monitor for unexpected behavior, update dependencies, respond to reports, and remove old versions that are no longer supported. Security work continues for as long as the software is used.

## Solved exercises

1. **Why is hiding an edit button not enough to protect a record?** A user may send a request directly. The trusted service must check authorization for the requested action.
2. **A security scanner reports no issues. Can the team conclude that the application is secure?** No. Scanners cover limited patterns and may miss design flaws, business-rule errors, and unknown weaknesses. Use review, tests, monitoring, and risk decisions too.
3. **A developer accidentally commits an access token and deletes it in a later commit. Is the secret safe?** Not necessarily. It may remain in repository history or copies. Revoke or rotate it, investigate use, and follow the incident process.
4. **Why track indirect dependencies as well as direct ones?** An application can include libraries through other packages, and weaknesses in those components can still affect the application.
5. **What is a good outcome of a threat model?** A record of important data flows, trust boundaries, plausible misuse cases, selected safeguards, assumptions, and owners for open risks.

## Solved coding challenge: check a mock dependency inventory

This small script reviews fictional dependency records for missing ownership, version control, or maintenance status. It does not contact a package service or inspect a project.

```python
dependencies = [
    {"name": "date-helper", "version": "2.4.1", "owner": "calendar team", "maintained": True},
    {"name": "old-parser", "version": "", "owner": "", "maintained": False},
]

for package in dependencies:
    issues = []
    if not package["version"]:
        issues.append("version not recorded")
    if not package["owner"]:
        issues.append("owner missing")
    if not package["maintained"]:
        issues.append("maintenance status needs review")

    result = ", ".join(issues) if issues else "record complete"
    print(f"{package['name']}: {result}")
```

The first record is complete for the fields in this simple example. The second needs a recorded version, a named owner, and a maintenance review. A complete inventory does not guarantee that a dependency is safe; it makes responsible review possible.

## Check your understanding

Build security into requirements, design, code, testing, release, and maintenance. Map data flows and trust boundaries, enforce permissions in trusted services, protect secrets, review dependencies, and test denial cases as carefully as successful ones.

## References

- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework); [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/); [NIST Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final)
