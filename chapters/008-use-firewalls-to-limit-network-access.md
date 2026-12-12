# Chapter 008 - Use Firewalls to Limit Network Access

A firewall applies traffic rules at a network boundary or on a device. It reduces unnecessary communication, but it does not make a vulnerable service safe by itself.

## Common firewall roles

- **Network firewall:** controls traffic between network zones or between an organization and external networks.
- **Host firewall:** controls inbound and outbound traffic for one computer or server.
- **Web application firewall:** evaluates web requests using application-aware rules. It can add a layer of defense but cannot replace secure application code.
- **Cloud firewall controls:** apply network access rules to cloud networks, virtual machines, or managed services.

## Rule design basics

A rule may match a direction, source, destination, protocol, port, and connection state. Rules should support a documented business requirement.

- Use least privilege: allow only the traffic that is required.
- Use default deny at boundaries where that fits the network design.
- Restrict administration to approved management paths.
- Review rule order because an earlier broad rule may override a later narrow one.
- Log useful denied or sensitive traffic without collecting unnecessary personal data.
- Assign an owner and review date to important exceptions.

Ingress means traffic entering a defined network or service. Egress means traffic leaving it. Both directions matter: a compromised device may attempt to contact an outside service.

## Stateful filtering

A stateful firewall tracks communication context. It can allow response traffic for an approved connection without creating a separate broad inbound rule. Exact behavior depends on the firewall and its configuration.

## Avoid common mistakes

- Do not open all ports to solve a connection problem.
- Do not assume a web application firewall fixes unsafe code.
- Do not add broad exceptions without an owner and expiration or review date.
- Do not disable endpoint protections as a shortcut.
- Test rule changes in a controlled process and preserve a rollback path.

## Solved exercises

1. **What does least privilege mean for a firewall rule?** Allow only the minimum required traffic between the necessary endpoints.
2. **Why review rule order?** A broad earlier rule may allow traffic that a later rule was intended to restrict.
3. **What is egress filtering?** Controlling traffic leaving a network or device.
4. **Can a web application firewall replace secure coding?** No. It is an additional layer, not a substitute.

## Solved coding challenge: evaluate a toy policy

Model a few fictional firewall rules and decide whether sample requests match. The script does not configure a firewall or send packets.

```python
allowed = {
    ("public", "web", 443),
    ("admin_net", "server_admin", 22),
}

requests = [
    ("public", "web", 443),
    ("public", "server_admin", 22),
    ("admin_net", "server_admin", 22),
]

for request in requests:
    decision = "allow" if request in allowed else "deny"
    print(f"{request}: {decision}")
```

The public web request and the approved management-network request are allowed. Public administration is denied. A real firewall policy needs protocol, destination, state, logging, ownership, and change controls as well.

## Check your understanding

Firewalls reduce reachable paths by enforcing explicit rules. Keep rules narrow, review both ingress and egress, monitor meaningful events, and combine network controls with secure systems and applications.

## References

- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework); [CISA cybersecurity resources](https://www.cisa.gov/cybersecurity)
