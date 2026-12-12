# Chapter 006 - Understand Network Layers

Network layers divide communication into smaller responsibilities. This model helps learners reason about where a fault or control belongs without needing to memorize every protocol first.

## The seven-layer reference model

| Layer | Main idea | Example |
| --- | --- | --- |
| 7. Application | Services used by applications | HTTP, DNS |
| 6. Presentation | Data representation and encryption concepts | encoding, TLS presentation functions |
| 5. Session | Conversation coordination | session management concepts |
| 4. Transport | End-to-end delivery and ports | TCP, UDP |
| 3. Network | Addressing and routing between networks | IP |
| 2. Data link | Delivery on the local link | Ethernet, Wi-Fi frames |
| 1. Physical | Signals and media | copper, fiber, radio |

This model is a teaching aid. Real protocol stacks do not always map cleanly to one layer.

## Compare with the internet protocol stack

A common practical model groups functions into link, internet, transport, and application layers. The link layer moves frames on the local network, the internet layer routes IP packets, the transport layer carries application data between endpoints, and the application layer defines service messages.

## Encapsulation

As data moves down a stack, each layer may add its own header. The receiving side processes those headers in reverse order. A simplified web request could be represented as:

```text
Application message
  inside a TCP segment
    inside an IP packet
      inside a Wi-Fi or Ethernet frame
```

Each layer has different metadata. A local network observer might see link-level information, while routers use network addresses to forward packets.

## Security controls by layer

- Physical: protect rooms and network equipment.
- Data link: use authenticated wireless access and control switch access.
- Network: segment networks and filter routes.
- Transport: restrict unnecessary services and use encrypted transport where appropriate.
- Application: authenticate users, validate input, and protect sessions.

No single layer replaces the others. A strong application password does not secure an exposed server room, and a firewall does not fix unsafe application logic.

## Solved exercises

1. **Which layer is associated with IP routing?** The network layer, commonly layer 3 in the seven-layer model.
2. **Which layer uses TCP and UDP?** The transport layer.
3. **What is encapsulation?** Wrapping data with layer-specific information as it moves through a communication stack.
4. **Can one firewall control replace application security?** No. Controls should be applied at appropriate layers.

## Solved coding challenge: model encapsulation on paper

Build nested data structures that represent a fictional message. This is only a teaching model and does not create or transmit network packets.

```python
message = {"application": "GET /catalog", "host": "shop.example"}
segment = {"transport": "TCP", "source_port": 51000, "destination_port": 443, "data": message}
packet = {"network": "IPv4", "source": "192.0.2.10", "destination": "192.0.2.20", "data": segment}
frame = {"link": "Ethernet", "data": packet}

print(frame["link"])
print(frame["data"]["network"])
print(frame["data"]["data"]["transport"])
print(frame["data"]["data"]["data"]["application"])
```

The output walks from the outer link label inward to the application message. The addresses and message are fictional documentation values.

## Check your understanding

Layers separate physical delivery, local-link delivery, routing, transport, and application behavior. Use the model to locate a security question, then choose controls across the relevant layers.

## References

- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework); [CISA cybersecurity resources](https://www.cisa.gov/cybersecurity)
