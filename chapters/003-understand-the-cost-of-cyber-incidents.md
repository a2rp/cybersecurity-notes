# Chapter 003 - Understand the Cost of Cyber Incidents

Cyber incidents can create costs beyond the first visible loss. A careful impact estimate helps an organization choose sensible prevention, response, and recovery measures.

## Direct and indirect costs

Direct costs may include fraudulent transfers, emergency technical support, replacement devices, legal advice, or restoring systems. Indirect costs may include lost sales, staff time, delayed work, customer support demand, contract penalties, and reduced trust.

Example: a small store loses access to its ordering system for one workday. The impact may include canceled orders, staff hours spent restoring service, expedited replacement equipment, and customer refunds.

## Map the business impact

For each important service, record:

- which business activity depends on it;
- which data it handles;
- how long the activity can be unavailable;
- who must be contacted if it fails;
- the safe recovery method and tested backup.

This helps teams prioritize restoration. A system that handles payroll or emergency care may have a different recovery priority from a nonessential internal bulletin board.

## Estimate risk without false precision

A simple planning estimate is:

`estimated annual loss = estimated event frequency × estimated cost per event`

If an event is estimated to occur once in five years, its annual frequency is 0.2. If one event could cost $10,000, the simplified annual estimate is $2,000. These estimates are uncertain and should be treated as planning aids, not predictions.

Consider both likelihood and impact. A low-frequency event can still deserve attention if its impact is severe or recovery would be difficult.

## Prevention, resilience, and transfer

- **Prevent:** reduce likelihood through updates, access controls, secure design, and staff procedures.
- **Detect:** monitor for unusual activity and create clear reporting paths.
- **Recover:** maintain backups, rehearsed procedures, and responsible ownership.
- **Transfer some financial risk:** contracts or insurance may cover defined losses, but they do not prevent harm and may exclude many circumstances.

Buying a tool alone does not eliminate risk. Measures need ownership, configuration, maintenance, and review.

## Solved exercises

1. **A company pays an emergency recovery team and also loses a day of sales. Which is direct?** The recovery team invoice is direct; lost sales are an indirect business impact.
2. **If an incident is estimated once every four years, what frequency is used in the simple annual formula?** 0.25 events per year.
3. **Does insurance prevent a breach?** No. It may transfer some defined financial costs after an event.
4. **Why are risk estimates uncertain?** Frequency and impact are estimated from incomplete information, and future conditions can change.

## Solved coding challenge: estimate a scenario cost

Build a transparent calculator for a fictional incident. Keep all values local and clearly labeled.

```python
response_hours = 18
hourly_rate = 85
recovery_cost = 2400
lost_orders = 12
average_order_value = 75

staff_cost = response_hours * hourly_rate
lost_sales = lost_orders * average_order_value
total_estimate = staff_cost + recovery_cost + lost_sales

print(f"Staff response: ${staff_cost:,.2f}")
print(f"Recovery support: ${recovery_cost:,.2f}")
print(f"Estimated lost sales: ${lost_sales:,.2f}")
print(f"Scenario estimate: ${total_estimate:,.2f}")
```

The estimate is $1,530 in staff time, $2,400 in recovery support, and $900 in lost sales, for a total of $4,830. It excludes other possible impacts and is not a forecast.

## Check your understanding

Incident costs can affect technology, operations, customers, and trust. Estimate them transparently, state assumptions, and pair prevention with detection and recovery planning.

## References

- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework); [NIST incident response guidance](https://csrc.nist.gov/pubs/sp/800/61/r2/final); [CISA incident response](https://www.cisa.gov/topics/cyber-threats-and-advisories/incident-response)
