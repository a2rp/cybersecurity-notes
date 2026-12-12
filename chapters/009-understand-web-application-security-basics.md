# Chapter 009 - Understand Web Application Security Basics

A web application combines a browser or client, a server, application logic, and often a database or external service. Security depends on every boundary in that path.

## Follow a request

1. A user opens an application in a browser.
2. The browser resolves the service name and establishes an encrypted connection when HTTPS is used.
3. The browser sends a request with a method, path, headers, and possibly a body.
4. The server authenticates the user if needed, checks authorization, validates input, and performs an operation.
5. The server returns a response with a status, headers, and possibly content.

For example, loading an order page may use a read request. Submitting a payment form changes data and requires stronger validation and authorization.

## Authentication and authorization

- **Authentication** asks, "Who are you?" A sign-in proves an identity using one or more factors.
- **Authorization** asks, "What are you allowed to do?" A user may be signed in but not permitted to view another customer's record.

Check authorization on the server for every protected operation. Hiding a button in the browser is not an access-control boundary.

## Sessions, cookies, and tokens

After sign-in, an application may use a session identifier stored in a cookie. The server uses it to associate future requests with a session. Protect session credentials with secure cookie attributes, expiration, rotation after sign-in, and logout invalidation. Never place passwords or sensitive personal details in a URL.

## Trust boundaries and input handling

Treat data from forms, URLs, files, browser storage, and external services as untrusted. Validate it on the server, use context-aware output encoding, and pass database values through parameterized APIs. These controls address different risks and should be used together.

## Useful response protections

- Use HTTPS for sensitive and authenticated traffic.
- Set cookies with appropriate `Secure`, `HttpOnly`, and `SameSite` attributes.
- Avoid exposing stack traces or secrets in error responses.
- Apply a content security policy and other browser protections suited to the application.
- Record security-relevant events without logging passwords, session tokens, or unnecessary sensitive data.
- Keep dependencies and server components maintained.

## Solved exercises

1. **A signed-in customer requests another customer's invoice. Which control should decide whether it is allowed?** Server-side authorization for that specific record.
2. **Is hiding an administrator button sufficient authorization?** No. A user can still make requests directly, so the server must enforce the permission.
3. **Why use parameterized database operations?** They keep data values separate from query structure and reduce injection risk.
4. **Name two protections for a session cookie.** For example, `Secure` and `HttpOnly`; `SameSite` is also useful.

## Solved coding challenge: review URL schemes safely

Inspect sample URL strings locally and flag non-HTTPS schemes. This script does not make a network request.

```python
samples = [("https", "portal.example"), ("http", "portal.example"), ("javascript", "")]

for scheme, host in samples:
    safe_scheme = scheme == "https" and bool(host)
    print(f"{scheme}: {'secure transport selected' if safe_scheme else 'review before use'}")
```

Only the first tuple passes this narrow scheme check. This does not establish that a destination is trustworthy or that its certificate and application are safe.

## Check your understanding

Web security depends on server-side identity and permission checks, safe handling of untrusted data, protected sessions, and maintained dependencies. Treat the browser as a client, not as a trusted enforcement point.

## References

- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework); [OWASP Top 10](https://owasp.org/www-project-top-ten/); [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
