# Chapter 012 - Protect Web Applications from Common Attacks

Web application attacks target weaknesses in input handling, identity checks, sessions, configuration, and dependencies. The safest learning approach is to understand the weakness and practice the defensive design.

## Broken access control

An application has broken access control when a user can perform an action or read a record beyond their permissions. Hiding links in the browser is not sufficient. Check authorization on the server for each requested object and action.

## Injection risks

Injection occurs when untrusted data is treated as part of a command or query. Keep data separate from instructions by using parameterized database APIs, structured process APIs, and context-aware output encoding.

```python
# Safe pattern with a parameterized query
cursor.execute("SELECT id, name FROM customers WHERE email = ?", (email,))
```

Do not build a query by joining user input into the query string. Validate expected data shape as an additional control, not as a replacement for parameterization.

## Cross-site scripting and output encoding

Cross-site scripting can occur when an application displays untrusted content as executable browser markup or script. Encode output for the context where it appears, use safe templating defaults, and avoid inserting untrusted values into script or HTML contexts.

## Cross-site request forgery

Cross-site request forgery abuses a browser's automatic inclusion of credentials to trigger an action the user did not intend. Use anti-CSRF tokens for state-changing requests, suitable cookie attributes, and re-authentication for sensitive actions.

## Authentication, sessions, and security configuration

Use well-maintained authentication components, multifactor authentication where appropriate, secure password storage, protected recovery flows, short-lived sessions for sensitive access, and careful error messages. Remove sample accounts, default credentials, debug modes, and unnecessary services before deployment.

## Dependency and file handling risks

Track dependency versions, review security updates, and remove components that are no longer needed. For uploads, validate type and size, store files outside executable paths, generate server-side names, and apply least-privilege access.

## Solved exercises

1. **Why is hiding an edit button insufficient?** A user can still send a request directly, so the server must verify permission.
2. **What does a parameterized query protect against?** It keeps user-provided values separate from query syntax, reducing injection risk.
3. **What is the purpose of output encoding?** It ensures untrusted text is displayed as data in the correct output context.
4. **Name one CSRF defense.** Anti-CSRF tokens for state-changing actions, combined with appropriate cookie settings.
5. **Where should uploaded files be stored?** In a controlled location that is not directly executed as application code.

## Solved coding challenge: query a local in-memory database safely

Create a tiny database and search it using a parameterized value. The example uses only an in-memory database and fictional records.

```python
import sqlite3

connection = sqlite3.connect(":memory:")
connection.execute("CREATE TABLE customers (id INTEGER, email TEXT)")
connection.executemany(
    "INSERT INTO customers VALUES (?, ?)",
    [(1, "lee@example.test"), (2, "sam@example.test")],
)

email = "lee@example.test"
rows = connection.execute(
    "SELECT id, email FROM customers WHERE email = ?",
    (email,),
).fetchall()

print(rows)
connection.close()
```

The result contains only the matching fictional row. The value is passed separately from the SQL statement, so it is treated as data.

## Check your understanding

Protect web applications by enforcing authorization on the server, separating data from commands, encoding output for its context, protecting state-changing requests, and maintaining dependencies and configuration.

## References

- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework); [OWASP Top 10](https://owasp.org/www-project-top-ten/); [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
