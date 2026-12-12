# Chapter 028 - Secure Cloud Services

Cloud services provide computing, storage, databases, identity, and applications through a provider. They can make services easier to scale, but a cloud service is not secure automatically. Security depends on how the provider and customer divide responsibilities and how the customer's accounts and resources are configured.

## Understand shared responsibility

The cloud provider protects parts of the underlying service, such as physical facilities and some platform components. The customer remains responsible for tasks such as choosing secure permissions, protecting data, managing identities, configuring resources, and using supported service settings.

The exact division depends on the service. With a virtual machine, the customer usually manages more of the operating system and applications. With a managed application, the provider may manage more platform components, but the customer still controls users, data, and many configuration choices.

Before adopting a service, write down who handles:

- Account and administrator security.
- Network exposure and access rules.
- Operating-system, platform, or application updates.
- Data classification, encryption, retention, and deletion.
- Logs, alerts, and incident notifications.
- Backups, restore testing, and service recovery.
- Supplier changes and service termination.

## Protect cloud identities

Cloud accounts can create or expose many resources. Protect the primary administrative identity carefully:

- Use strong authentication and multifactor authentication.
- Use separate everyday and administrative identities.
- Avoid shared administrator accounts.
- Grant roles with the smallest required permissions.
- Use temporary elevated access where available.
- Review accounts, keys, and roles regularly.
- Remove access quickly when a person or supplier no longer needs it.
- Protect recovery methods and emergency accounts.

Automation identities also need owners, limited permissions, protected credentials, and a rotation or expiration plan. Avoid long-lived keys when a safer managed identity method is available.

## Limit network and service exposure

Create a simple map of resources that are reachable from the public internet, internal networks, or private service connections. Public reachability should be intentional and reviewed.

- Expose only the service endpoints that users need.
- Restrict administrative interfaces to approved access paths.
- Separate public application components from databases and management systems.
- Use narrow network rules with known sources and purposes.
- Remove temporary test endpoints after testing ends.
- Review changes that make a resource public or widen access.

Network isolation helps, but it does not replace identity checks or application authorization. A private network can still contain compromised accounts or unsafe services.

## Protect cloud data and storage

Cloud storage may be public, private, or shared with selected identities. A mistaken permission can expose data widely.

For each data store:

1. Identify the information and its owner.
2. Set the intended audience and access purpose.
3. Apply the narrowest permissions that support the task.
4. Use encryption settings appropriate to the information.
5. Limit where copies and exports can be created.
6. Enable logs for important access and permission changes.
7. Define retention, deletion, backup, and restore responsibilities.
8. Recheck access after migrations, application changes, and staff departures.

Encryption does not repair public access settings. If a storage resource is intentionally public, encrypted transport alone will not prevent unauthorized reading of its contents.

## Use safe configuration and change control

Cloud resources can be created quickly, which can also create unmanaged resources. Use approved account structures, tags, configuration baselines, and infrastructure change processes.

- Keep development, testing, and production environments separate.
- Use approved templates and configuration checks.
- Require review for high-impact permission and exposure changes.
- Track resource owners, purpose, environment, and data sensitivity.
- Remove unused resources and stale credentials.
- Record changes so unexpected settings can be investigated.

Configuration tools can identify common mistakes, but review their scope and results. A clean report does not prove that the design meets the service's needs.

## Logging, monitoring, and response

Enable useful audit records for sign-ins, permission changes, resource creation, data access where appropriate, and administrative actions. Protect logs from unauthorized changes and limit access to people who need them.

Decide who reviews alerts and how they escalate. Logs should have reliable timestamps and a retention period that matches operational, legal, and privacy requirements. Avoid collecting more sensitive information than is necessary.

Include the cloud provider in the incident contact plan. Know how to report an issue, preserve available records, revoke credentials, isolate resources, and restore service using approved procedures.

## Backups and recovery

Cloud availability is not the same as a backup. A service can be available while data is accidentally deleted, corrupted, or encrypted by an attacker.

- Identify which data and configurations must be recoverable.
- Define how much data loss and downtime the service can tolerate.
- Protect backups from the same routine accounts that can alter production data.
- Keep backup copies in a suitable separate location or protection boundary.
- Test restoration and record the result.
- Check that application settings, keys, and dependencies are available during recovery.

## Solved exercises

1. **The provider maintains the cloud data center. Is the customer responsible for data permissions?** Usually yes. Physical infrastructure and customer data access are different parts of the responsibility model.
2. **A storage container has encryption enabled but allows public reads. Is the data private?** No. Encryption in transit or at rest does not fix an access rule that permits anyone to read the data.
3. **Why give an automation account only narrow permissions?** If its credential is exposed or its code has a defect, limited permissions reduce the actions available to the account.
4. **Does provider uptime replace backups?** No. Availability does not guarantee that deleted, corrupted, or maliciously changed data can be restored.
5. **What should happen after a cloud resource is made public by mistake?** Follow the incident process, restrict access promptly through an authorized change, preserve relevant logs, identify exposed data and duration, notify responsible owners, and address the cause.

## Solved coding challenge: review mock cloud settings

The script checks fictional resource settings for a few obvious review conditions. It does not connect to a cloud account or change resources.

```python
resources = [
    {"name": "public-site", "public": True, "approved_public": True, "owner": "web team", "logging": True},
    {"name": "customer-archive", "public": True, "approved_public": False, "owner": "", "logging": False},
]

for resource in resources:
    issues = []
    if resource["public"] and not resource["approved_public"]:
        issues.append("public access is not approved")
    if not resource["owner"]:
        issues.append("owner is missing")
    if not resource["logging"]:
        issues.append("logging is disabled")

    result = ", ".join(issues) if issues else "sample checks passed"
    print(f"{resource['name']}: {result}")
```

The public site passes these sample checks because its public purpose is approved, it has an owner, and logging is enabled. The customer archive is flagged for public access, missing ownership, and disabled logging. A real review must also check the data, access policy, encryption, retention, and recovery plan.

## Check your understanding

Cloud security depends on clear responsibility, protected identities, narrow permissions, intentional exposure, safe data settings, useful logs, and tested recovery. Confirm the customer and provider responsibilities for every service instead of assuming the provider handles all security work.

## References

- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework); [CISA Cloud Security Technical Reference Architecture](https://www.cisa.gov/resources-tools/resources/cloud-security-technical-reference-architecture)
