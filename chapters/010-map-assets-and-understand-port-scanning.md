# Chapter 010 - Map Assets and Understand Port Scanning

Asset mapping helps defenders know which devices and services they are responsible for protecting. Port scanning is an active way to ask a host which network services appear reachable, so it must be limited to an authorized scope.

## Start with an approved inventory

An inventory can record an asset owner, business purpose, address, operating system, exposed services, sensitivity, and patch status. Keep it current as devices are added, changed, or retired.

Passive sources such as cloud inventories, endpoint management systems, and network configuration records can reveal assets without probing each host. Active checks can validate what is reachable, but may trigger alerts or affect fragile systems.

## What a port scan tells you

A scan can classify a checked port as reachable, closed, or filtered based on responses and timeouts. These are observations from one location at one time. They do not prove what software is installed, whether a vulnerability exists, or whether the service is secure.

Differences in firewalls, routing, host configuration, and timing can change results. Confirm findings with the asset owner and approved system records.

## Set safe scope before any active test

- Get written authorization from the asset owner.
- Record exact addresses, networks, allowed checks, date, time, and contact person.
- Exclude third-party, production-critical, and personal systems unless approval explicitly covers them.
- Use the least intrusive method that answers the defensive question.
- Agree on rate limits, monitoring contacts, and a stop condition.
- Record the activity and share findings only with approved recipients.

This chapter does not provide instructions for scanning public targets. Learners should use a local isolated lab or a specifically authorized training environment.

## Turn findings into remediation

Compare observed services with the approved service list. Ask whether each service has an owner and a business need. Remove or restrict unnecessary exposure through the normal change process, then verify using approved controls.

## Solved exercises

1. **Does a reachable port prove that the service is vulnerable?** No. It only indicates that a service or filter responded in a particular way.
2. **Why can active checks affect a fragile device?** They create traffic that may trigger resource use, alarms, or unexpected behavior.
3. **What must be decided before an authorized scan?** Exact scope, timing, allowed methods, contacts, limits, and stop conditions.
4. **What is a safer first inventory source?** A trusted asset-management or endpoint-management record, when available.

## Solved coding challenge: compare mock inventory records

Compare fictional expected services with fictional observations. The program sends no probes and does not contain real addresses.

```python
approved = {
    "training-web-1": {443},
    "training-admin-1": {22},
}

observed = {
    "training-web-1": {443, 8080},
    "training-admin-1": {22},
}

for host, ports in observed.items():
    expected = approved.get(host, set())
    unexpected = ports - expected
    if unexpected:
        print(f"{host}: review unexpected services {sorted(unexpected)}")
    else:
        print(f"{host}: matches the approved service list")
```

The mock web host has unexpected port 8080 and is flagged for owner review. The admin host matches its expected record. A record mismatch is a question for investigation, not automatic proof of compromise.

## Check your understanding

Asset mapping supports defensive decisions, while scanning is an active test with operational and legal boundaries. Confirm scope before testing, interpret results cautiously, and route unexpected services to their owners for review.

## References

- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework); [CISA cybersecurity resources](https://www.cisa.gov/cybersecurity)
