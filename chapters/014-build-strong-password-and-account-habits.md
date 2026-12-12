# Chapter 014 - Build Strong Password and Account Habits

Passwords protect accounts only when they are hard to guess, unique, and stored safely. Account security also depends on recovery options, sign-in monitoring, and multifactor authentication.

## Use unique passwords

Do not reuse a password between sites. If one service is breached, reused credentials may put other accounts at risk. A password manager can generate and store long, unique passwords so you do not have to memorize each one.

Prefer a long passphrase when a password must be memorized. Avoid predictable substitutions, personal details, and common phrases. Length and uniqueness are generally more useful than rules that force a predictable pattern.

## Add another authentication factor

Multifactor authentication combines different proof types, such as something you know, something you possess, or a biometric. An authenticator application, hardware security key, or passkey can reduce risk if a password is exposed. Protect recovery codes and never share one-time codes with someone who contacts you unexpectedly.

## How services should store passwords

Applications should not store passwords in readable form or use ordinary fast hashes alone. They should use a password-specific, deliberately slow hashing scheme with a unique random salt for each account, configured using current guidance and maintained libraries. The server should also limit repeated attempts, monitor suspicious patterns, and protect reset flows.

Encryption and hashing solve different problems. Encryption is reversible with a key; password hashing is designed so the original password is not directly recovered from the stored verifier.

## Account recovery and monitoring

Use recovery methods you control. Keep recovery email and phone details current, secure them with multifactor authentication, and save recovery codes in a protected place. Review sign-in alerts, active sessions, connected applications, and recent security changes.

## Solved exercises

1. **Why should each account have a unique password?** A password exposed by one service cannot directly unlock another account that uses a different password.
2. **What does multifactor authentication add?** An additional independent proof of identity beyond the password.
3. **Should an application store a readable password?** No. It should store a salted password hash produced with a password-specific hashing scheme.
4. **Is hashing the same as encryption?** No. Encryption is reversible with a key; password hashing is designed as a one-way verification process.
5. **What should a user do after an unexpected sign-in alert?** Use the account's trusted security flow, review sessions, change a reused or exposed password, and report the event if needed.

## Solved coding challenge: check a local password length policy

This small exercise checks only length and does not claim to measure password strength. It uses hidden input and does not save or print the password.

```python
from getpass import getpass

candidate = getpass("Enter a test password: ")
minimum_length = 14

if len(candidate) >= minimum_length:
    print("Length requirement met. Use a unique password and store it safely.")
else:
    print(f"Use at least {minimum_length} characters.")

candidate = None
```

The program reports only whether the length threshold is met. It cannot detect reuse, common phrases, compromised passwords, or predictability. For an actual account, use a password manager and the service's supported sign-in protections.

## Check your understanding

Use long, unique credentials, store them with a password manager, add multifactor authentication, and secure recovery paths. Applications should use password-specific hashing and careful rate limits rather than storing readable secrets.

## References

- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework); [CISA Secure Our World](https://www.cisa.gov/secure-our-world); [NIST Digital Identity Guidelines](https://pages.nist.gov/800-63-4/)
