# Chapter 007 - Understand Transport Protocols and Ports

Transport protocols carry data between applications on different devices. Ports help a device deliver incoming data to the right service.

## TCP and UDP

- **TCP** establishes a connection, tracks ordered delivery, and retransmits missing data. Web pages, file transfers, and many database connections use TCP.
- **UDP** sends independent datagrams without TCP's connection and delivery guarantees. It can be useful when low delay matters or the application handles recovery itself. DNS and many real-time services can use UDP.

Neither protocol is automatically secure. Security depends on the application, encryption, identity checks, and configuration.

## Understand port numbers

A port is a number associated with a service on a device. A network address identifies the device or interface, while a port helps identify the service endpoint.

Common examples include TCP 443 for HTTPS, TCP 22 for SSH administration, and TCP 25 for SMTP mail transfer. These are conventions, not proof that a service is safe or even running.

## Connection basics

TCP uses a handshake to establish communication, tracks sequence information, and closes connections. Firewalls can use connection state to decide whether a packet belongs to an allowed conversation. UDP does not provide the same connection state at the protocol level, though firewalls may track recent traffic to make policy decisions.

## Protect services with minimal exposure

- Allow only services that a business need requires.
- Restrict administrative access to approved networks and identities.
- Use encrypted protocols and strong authentication.
- Remove unused services and change default configurations.
- Monitor approved services and review rules periodically.
- Keep application and operating system updates current.

Changing a service to an unusual port does not replace authentication or encryption. A port number is not a secret security control.

## Solved exercises

1. **Which protocol provides ordered delivery and retransmission?** TCP.
2. **Does UDP mean that an application is unsafe?** No. It has different delivery behavior; the complete service design determines security.
3. **What does a port help identify?** The service endpoint on a device.
4. **Does TCP port 443 prove that a server is correctly secured?** No. It is only a common port convention.

## Solved coding challenge: review a sample inbound policy

Check a fictional firewall policy for unnecessary public services. The script evaluates static records only and does not connect to any system.

```python
rules = [
    {"service": "web", "port": 443, "source": "public", "needed": True},
    {"service": "admin", "port": 22, "source": "public", "needed": True},
    {"service": "database", "port": 5432, "source": "public", "needed": False},
]

for rule in rules:
    if not rule["needed"]:
        result = "remove: service is not required"
    elif rule["source"] == "public" and rule["service"] in {"admin", "database"}:
        result = "review: restrict to approved network"
    else:
        result = "document and monitor"
    print(f"{rule['service']}:{rule['port']} -> {result}")
```

The public administration rule is flagged for restriction, and the unneeded database rule is marked for removal. A real change must follow the organization's change process and be verified by the service owner.

## Check your understanding

TCP and UDP provide different transport behavior. Ports direct traffic to services, but the number alone does not establish trust. Minimize exposed services and protect administration with identity checks, encryption, and limited network access.

## References

- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework); [CISA cybersecurity resources](https://www.cisa.gov/cybersecurity)
