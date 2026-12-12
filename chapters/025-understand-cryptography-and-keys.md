# Chapter 025 - Understand Cryptography and Keys

Cryptography uses mathematical methods to protect information and verify digital activity. It can help keep information private, reveal unauthorized changes, verify who signed a message, and establish trust between systems.

Cryptography is easy to misuse. Use well-maintained libraries and established protocols. Do not invent your own cipher, password storage scheme, or key exchange method.

## Encryption and decryption

**Encryption** transforms readable information, called plaintext, into ciphertext using an algorithm and a key. **Decryption** uses the appropriate key to recover the plaintext.

Encryption protects confidentiality only when keys are protected and the implementation is used correctly. If an attacker can obtain both the encrypted data and its key, encryption may not protect the data.

### Symmetric encryption

Symmetric encryption uses the same secret key to encrypt and decrypt data. It is efficient for large amounts of information. The key must be shared securely with every party that needs to decrypt the data.

Example: a laptop encrypts stored files with a device key. Someone who steals the powered-off laptop should not be able to read the files without an authorized unlock process.

### Asymmetric cryptography

Asymmetric cryptography uses a related key pair: a **public key** and a **private key**. The public key can be shared. The private key must be protected.

Depending on the protocol, public-key cryptography can help establish shared secrets or verify digital signatures. It is commonly combined with symmetric encryption because symmetric methods are efficient for the actual data transfer.

## Hashing is not encryption

A **cryptographic hash function** maps input data to a fixed-length digest. The same input produces the same digest, and a small input change should produce a very different digest.

Hashing is one-way by design. There is no decryption key that turns a digest back into the original message. A plain hash can help compare data, but by itself it does not prove who created the data because anyone can calculate a new digest.

For passwords, fast general-purpose hashes are not sufficient protection. Password storage should use a dedicated password-hashing scheme with a unique salt and a deliberately expensive work factor, through a trusted implementation. Never store a user's password as readable text.

## Salts, message authentication, and signatures

- A **salt** is a unique random value stored with a password hash. It helps prevent identical passwords from producing identical stored results and makes precomputed lookup attacks less useful.
- A **message authentication code (MAC)** uses a shared secret key to verify that a message has not changed and was produced by someone holding that key.
- A **digital signature** uses a private key to sign data and a corresponding public key to verify the signature. It supports integrity and evidence of control of the signing key, but does not encrypt the data or prove that the key holder is a particular person unless the key's identity is trusted.

Do not treat a checksum, a plain hash, a MAC, a signature, and encryption as interchangeable. Each solves a different problem.

## Certificates and trust

A **digital certificate** binds a public key to identity information, subject to a trusted issuer and the certificate's rules. A **certificate authority** signs certificates as part of a trust system. A client checks whether the certificate is valid for the service name, within its validity dates, properly signed, and not rejected by the relevant trust process.

When a browser or application reports a certificate warning, do not bypass it casually. The warning can indicate a misconfiguration, an expired certificate, an unexpected service, or an interception risk. Confirm through an approved support channel.

## TLS in everyday use

Transport Layer Security (TLS) protects communication between applications, such as a browser and a web service. A simplified connection process is:

1. The client requests a protected connection.
2. The service presents its certificate and supported cryptographic options.
3. The client checks that the certificate is valid for the intended service and chains to a trusted issuer.
4. The parties establish session keys using the protocol's approved mechanisms.
5. They exchange protected data using symmetric encryption and integrity protection.

TLS protects a communication path. It does not guarantee that the service itself is honest, that a device is free of malware, or that data is safe after it reaches the destination.

## Key management

Key management covers how keys are created, stored, accessed, rotated, backed up, revoked, and destroyed. Good cryptography can fail when key management is weak.

- Create keys using trusted cryptographic tools and secure random sources.
- Restrict key access to identities and services that need it.
- Keep private keys and secrets out of source code and public files.
- Use approved secret storage rather than copying secrets into scripts or chat.
- Rotate keys when required by policy, exposure, or a planned lifecycle.
- Revoke a compromised key and update systems that trusted it.
- Keep recovery copies only where necessary and protect them separately.
- Record ownership, purpose, and expiration or review dates.

Do not reuse one key for unrelated purposes. Separate keys by service and environment where practical, so a problem in one area does not expose every system.

## Choose the right protection

| Need | Common tool | What it does not automatically do |
| --- | --- | --- |
| Keep stored files private | Encryption | Prove who changed a file |
| Compare file contents | Cryptographic hash | Prove the file came from a particular sender |
| Verify a message from a shared-key holder | MAC | Identify a person unless key ownership is managed |
| Verify data signed by a private key | Digital signature | Hide the signed data |
| Protect data sent between systems | TLS | Protect a compromised endpoint or the data after receipt |

## Solved exercises

1. **Can ciphertext be recovered by decrypting a hash?** No. A hash is designed as a one-way digest, while encryption is designed to be reversed with the appropriate key.
2. **A file's plain hash matches a value sent beside the file. Does that prove who sent it?** No. An attacker who can replace the file can also replace the hash. Use a trusted signature or authenticated channel to establish origin.
3. **Why does password storage need a unique salt?** It makes equal passwords produce different stored values and reduces the usefulness of precomputed tables. The salt is not a secret and does not replace a purpose-built password-hashing scheme.
4. **Does a valid TLS connection prove that a website is safe to use?** No. It protects the connection to the authenticated service, but the service could still be malicious, compromised, or misuse submitted information.
5. **What should happen after a private signing key is suspected to be exposed?** Follow the response plan to revoke or replace it, identify systems that trust it, issue a replacement, and investigate potential misuse.

## Solved coding challenge: compare file-like text digests

This example calculates SHA-256 digests for two fictional messages and reports whether they match. It demonstrates comparison only. A plain digest does not authenticate its source.

```python
import hashlib

original = b"approved course schedule"
copy = b"approved course schedule"
changed = b"updated course schedule"

def sha256_digest(data):
    return hashlib.sha256(data).hexdigest()

original_digest = sha256_digest(original)
copy_digest = sha256_digest(copy)
changed_digest = sha256_digest(changed)

print("original matches copy:", original_digest == copy_digest)
print("original matches changed text:", original_digest == changed_digest)
```

The first result is `True` and the second is `False`. Real applications should use a trusted library and authenticated methods when they need to verify the sender or protect messages from intentional replacement.

## Check your understanding

Encryption protects confidentiality, hashes summarize data, MACs authenticate with a shared secret, signatures are verified with a public key, and certificates help establish trust in public keys. Secure systems also need careful key storage, access control, rotation, revocation, and recovery.

## References

- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework); [CISA cybersecurity resources](https://www.cisa.gov/cybersecurity)
