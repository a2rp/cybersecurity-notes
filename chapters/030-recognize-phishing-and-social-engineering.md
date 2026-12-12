# Chapter 030 - Recognize Phishing and Social Engineering

Social engineering uses deception or pressure to influence a person into revealing information, approving access, sending money, or taking an unsafe action. **Phishing** is a common form delivered through messages, calls, websites, or other communication channels.

Attackers often imitate a trusted person or service and try to create urgency, fear, curiosity, or a sense of routine. A polished message can still be deceptive, and a spelling mistake alone does not prove that a message is malicious.

## Common social engineering patterns

- **Credential phishing:** a message asks the recipient to sign in through a deceptive page.
- **Attachment lure:** a file or document claims to contain an invoice, delivery notice, schedule, or report.
- **Impersonation:** someone pretends to be a manager, supplier, coworker, or support worker.
- **Urgent payment change:** a request asks finance staff to change bank details or send money quickly.
- **MFA fatigue:** repeated unexpected sign-in approval prompts try to persuade a user to accept one.
- **Pretexting:** a person invents a story or role to make a request seem legitimate.
- **Quid pro quo:** the attacker offers help, a reward, or access in exchange for information or an action.
- **Physical social engineering:** a person uses a false explanation to enter a restricted area or follow an employee through a secure door.

## Clues to review carefully

Look for combinations of signals:

- The request is unexpected or outside the sender's normal role.
- It creates unusual urgency, secrecy, or pressure to bypass a process.
- It asks for a password, recovery code, payment, gift card, or MFA approval.
- The sender identity or reply path does not match the expected person or service.
- A link or attachment is unrelated to the task or was not expected.
- The request changes payment, payroll, access, or sensitive account details.
- The message asks the recipient to move the conversation to an unapproved channel.

Displayed sender names can be misleading, and legitimate messages can have unusual details. Treat clues as reasons to verify, not as proof by themselves.

## Verify through a separate trusted path

Do not use a phone number or contact link included in a suspicious message to verify the request. Use a known address book entry, previously established number, approved internal directory, or official support workflow.

For high-impact requests, use a second person or an approval process. For example, confirm a supplier bank-detail change using a known contact method and require the normal independent approval. Do not allow urgency to replace verification.

## Email protections and safe habits

Organizations can reduce email risk with:

- Sender-domain authentication and policy checks.
- Filtering for suspicious attachments, links, and impersonation.
- Multifactor authentication and protected account recovery.
- Limits on automatic forwarding and external file sharing.
- Clear reporting tools and a responsive support process.
- Training that encourages reporting without blame.

Email protections reduce risk but do not catch every deceptive message. Keep applications updated and use a password manager so fake sign-in pages are less likely to receive credentials for a different service.

## If you clicked or shared information

Report quickly, even if you are unsure. Provide the message, approximate time, device, and action taken using the approved reporting path. Do not forward the message broadly or hide what happened.

Follow the organization's response instructions. Possible actions include revoking a session, resetting a credential from a trusted device, alerting the account owner, blocking a message, or checking financial transactions. Do not make unapproved changes that could affect evidence or other users.

If a payment was sent, contact the relevant financial institution and internal response contact promptly using known contact details. If personal accounts are involved, use the provider's official recovery process from a trusted device.

## Solved exercises

1. **A message says a manager needs a gift card code immediately and asks for secrecy. What should you do?** Do not buy or send it. Verify the request through a known independent channel and report the suspicious message.
2. **The sender name matches a supplier, but the bank details changed. Is the name enough proof?** No. Verify through a previously known supplier contact and follow the required independent approval process.
3. **A user approves an unexpected MFA prompt because it keeps appearing. What should they do next?** Report immediately and follow account-response instructions, such as revoking sessions and resetting credentials through a trusted device.
4. **A message has perfect grammar and a familiar logo. Does that prove it is safe?** No. Branding and grammar can be copied. Verify unexpected or sensitive requests by a separate trusted path.
5. **Why should staff be encouraged to report mistakes quickly without blame?** Quick reporting can reduce the time an attacker has access and helps responders act while useful details are still available.

## Solved coding challenge: triage fictional message scenarios

The example uses fictional scenarios and a simple review checklist. It highlights messages that need verification, but it does not decide whether a real message is malicious.

```python
messages = [
    {"name": "routine schedule", "unexpected": False, "requests_secret": False, "urgent": False, "changes_payment": False},
    {"name": "urgent bank change", "unexpected": True, "requests_secret": False, "urgent": True, "changes_payment": True},
    {"name": "password reset prompt", "unexpected": True, "requests_secret": True, "urgent": True, "changes_payment": False},
]

for message in messages:
    reasons = []
    if message["unexpected"]:
        reasons.append("unexpected request")
    if message["requests_secret"]:
        reasons.append("asks for a secret")
    if message["urgent"]:
        reasons.append("uses urgency")
    if message["changes_payment"]:
        reasons.append("changes payment details")

    if reasons:
        print(f"{message['name']}: verify independently ({'; '.join(reasons)})")
    else:
        print(f"{message['name']}: no sample warning signals, continue normal checks")
```

The bank change and password reset prompt are flagged for independent verification. The routine schedule has no listed warning signals, but the example cannot establish that a real message is safe. Verify sensitive or unexpected requests even when a simple checklist finds no warning.

## Check your understanding

Social engineering targets decisions as well as technology. Pause when a request is unexpected, urgent, secret, or asks for credentials, money, or approval. Verify using an independently known path, follow approval procedures, and report mistakes promptly.

## References

- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework); [CISA Secure Our World](https://www.cisa.gov/secure-our-world)
