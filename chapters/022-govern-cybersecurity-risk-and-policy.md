# Chapter 022 - Govern Cybersecurity Risk and Policy

Cybersecurity governance is how an organization decides what it needs to protect, who is responsible, which risks it will address first, and how it checks that its decisions are working. Governance connects technical security work to the organization's purpose, people, services, and obligations.

Governance does not mean that managers choose every technical setting. It means the organization sets direction and assigns responsibility so teams can make consistent security decisions. A small club, a school, and a large company all need governance, even if their documents and teams look different.

## Why governance matters

Imagine a school uses an online portal for grades. The technology team can secure the portal, but it also needs answers to questions such as:

- Which records are private?
- Who may view or change grades?
- Who approves new access?
- How quickly must a reported incident be handled?
- Who decides whether a service can be taken offline for repairs?
- What must happen if the portal provider reports a breach?

Governance provides the decision-making structure for those questions. Without it, teams may apply controls inconsistently, leave important risks without an owner, or make changes that conflict with the organization's needs.

## The governance building blocks

### Context and important outcomes

Start by understanding what the organization does and what would be harmed if a service failed or information was exposed. List important services, data, users, suppliers, and dependencies.

For a small online shop, important outcomes might include:

- Customers can place orders during business hours.
- Payment details are handled by an approved payment provider.
- Staff can access only the customer information needed for their work.
- Orders and customer messages can be restored after accidental deletion.

Security priorities should support these outcomes. A control that protects information but makes a critical service unusable may need adjustment.

### Roles and accountability

Every important risk and security decision should have an accountable owner. A role can be assigned to a person or a team, but responsibility should be clear.

| Role | Example responsibility |
| --- | --- |
| Service owner | Explains the service's purpose, users, and availability needs |
| Data owner | Classifies information and approves who may access it |
| Security lead | Advises on controls, reviews risks, and coordinates security work |
| System administrator | Applies approved technical settings and records changes |
| Staff member | Follows procedures and reports suspicious activity |
| Executive or sponsor | Approves major risk decisions and provides resources |

In a small organization, one person may hold several roles. Separate approval from implementation when practical, especially for sensitive access and high-impact changes.

### Risk appetite and tolerance

**Risk appetite** is the broad amount and type of risk an organization is willing to take while pursuing its goals. **Risk tolerance** describes acceptable variation for a particular activity or outcome.

Example: a school may have very low tolerance for unauthorized changes to grades. It may accept a short planned portal outage for updates, but not the possibility that any student can view another student's records.

Risk appetite is not a reason to ignore a risk. A decision to accept risk should have a named approver, a reason, an expiration or review date, and a plan if conditions change.

### Policies, standards, procedures, and guidelines

These documents have different jobs:

- A **policy** states a high-level rule or expectation. Example: sensitive records must be available only to approved people.
- A **standard** defines a specific required baseline. Example: administrator accounts must use multifactor authentication.
- A **procedure** gives the steps to perform a task. Example: how a manager requests access for a new employee.
- A **guideline** offers recommended practices where context may vary. Example: tips for choosing a secure workspace when working remotely.

Documents should be understandable, assigned an owner, approved by the right authority, communicated to the people who need them, and reviewed periodically. A policy that nobody knows about or can follow is not an effective control.

## A practical risk management cycle

Use a repeatable process instead of treating every risk as an emergency:

1. **Set the context:** identify the service, data, users, dependencies, and business impact.
2. **Describe a risk:** state what could happen, how it could happen, and what the consequence would be.
3. **Estimate likelihood and impact:** use consistent categories such as low, medium, and high, or a simple numeric scale.
4. **Choose a response:** avoid, reduce, share or transfer, or accept the risk.
5. **Assign an owner and due date:** name the person responsible for the next action.
6. **Record the decision:** keep the reason, chosen controls, remaining risk, and approval.
7. **Review the risk:** revisit it after changes, incidents, new threats, or on a planned schedule.

Write risks as complete statements. For example:

> Because the shop uses one shared administrator account, a former worker could retain access and change product or customer records. The impact could include fraud and loss of customer trust.

This is clearer than writing only "weak admin security" because it connects a cause to an event and a consequence.

## Risk response options

- **Avoid:** stop the activity that creates the risk. Example: stop storing a type of sensitive data that the service does not need.
- **Reduce:** add or improve controls. Example: give each administrator an individual account, require multifactor authentication, and review access monthly.
- **Share or transfer:** arrange for another party to take on part of the financial or operational impact. Insurance can transfer some financial cost, but it does not remove the security responsibility.
- **Accept:** knowingly keep the remaining risk when an authorized decision-maker approves it. Record why, who approved it, and when it will be reviewed.

Most real decisions combine responses. A business might reduce the likelihood of an outage with maintenance and backups while accepting a small amount of planned downtime.

## A beginner risk register

A **risk register** is a working list of risks and decisions. Keep it short enough to maintain and detailed enough to act on.

| ID | Risk statement | Likelihood | Impact | Owner | Response | Due or review date | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R-01 | Shared administrator access could allow an unapproved change | 3 | 5 | Service owner | Reduce with individual accounts and review | 2026-12-21 | In progress |
| R-02 | An untested backup may not restore orders after deletion | 2 | 4 | Operations lead | Reduce with a restore test | 2026-12-18 | Open |

The numbers above are example ratings, not universal measurements. Define what each number means before comparing items. A score can help organize discussion, but it cannot replace judgment, context, or an accountable decision.

## Suppliers and shared responsibility

Organizations depend on software providers, hosting services, payment processors, contractors, and other suppliers. A supplier can reduce operational work, but it does not make the organization's risks disappear.

Before relying on a supplier, identify:

- What information and systems the supplier can access.
- Which security tasks the supplier performs and which remain yours.
- How the supplier reports incidents and service interruptions.
- How access is removed when a contract ends.
- How data is returned or securely deleted at the end of service.
- Who inside your organization reviews the relationship.

Keep the review proportionate. A supplier that handles public event dates has a different risk profile from one that processes employee identity records.

## Governance review and improvement

Governance is ongoing. Review the risk register, policy exceptions, access decisions, supplier relationships, incidents, and overdue actions. Ask whether the controls still match the service and whether the people responsible have the time and authority to do the work.

Use simple measures that help a decision, such as the number of overdue high-priority actions, the time to remove access after a worker leaves, or the proportion of critical backups with a successful restore test. A metric should prompt investigation, not encourage people to hide problems to improve a number.

## Solved exercises

1. **A policy says only approved staff may view student records. What does it define?** It defines a high-level expectation. A standard or procedure should explain how approval and access are implemented.
2. **Who should own the risk that a critical service cannot be restored?** A named service or business owner should be accountable for the outcome, working with technical staff who maintain and test recovery controls.
3. **An organization buys cyber insurance. Has the security risk disappeared?** No. Insurance may transfer some financial impact, but it does not prevent incidents or remove legal, operational, and trust consequences.
4. **A risk has a high score but no owner. What is the immediate governance gap?** No one is accountable for deciding or tracking the response. Assign an owner and an authorized decision-maker.
5. **Why record an accepted risk with a review date?** Conditions can change. The date ensures the decision is reconsidered instead of remaining accepted forever by default.

## Solved coding challenge: make a small risk register report

Use fictional records to calculate a simple priority score and list risks from highest to lowest. The script does not inspect systems or make an automatic risk decision.

```python
risks = [
    {"id": "R-01", "title": "Shared administrator account", "likelihood": 3, "impact": 5, "owner": "Service owner"},
    {"id": "R-02", "title": "Backup restore not tested", "likelihood": 2, "impact": 4, "owner": "Operations lead"},
    {"id": "R-03", "title": "Staff unsure how to report a message", "likelihood": 3, "impact": 2, "owner": "Team manager"},
]

for risk in risks:
    risk["score"] = risk["likelihood"] * risk["impact"]

risks.sort(key=lambda risk: risk["score"], reverse=True)

for risk in risks:
    print(
        f"{risk['id']} | score {risk['score']} | {risk['title']} "
        f"| owner: {risk['owner']}"
    )
```

The output ranks the shared administrator account first with a score of 15, the untested restore second with 8, and the reporting gap third with 6. The score is only a sorting aid. A real owner must consider context, existing controls, uncertainty, and the organization's risk criteria before choosing a response.

## Check your understanding

Governance sets security direction, clarifies responsibility, and connects risk decisions to the organization's goals. Use clear risk statements, give each risk an owner, select a documented response, and review decisions when conditions change. Policies provide expectations, while standards and procedures turn those expectations into repeatable work.

## References

- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework); [CISA cybersecurity resources](https://www.cisa.gov/cybersecurity)
