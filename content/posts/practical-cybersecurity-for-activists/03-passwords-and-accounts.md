---
title: "Practical Cybersecurity for Activists, Part 3: Passwords, Passkeys, and Two-Factor Authentication"
date: 2026-12-23
draft: true
---

## Outline

- **How accounts actually get compromised**
  - Credential stuffing: reused passwords from breaches tried on other sites
  - Phishing: fake login pages, often targeted at activists specifically
  - SIM swapping: taking over your phone number to intercept SMS codes
  - Account recovery abuse: guessable security questions, compromised recovery email
- **Password managers**
  - Why humans can't remember hundreds of unique strong passwords
  - Options: Bitwarden, 1Password, KeePassXC (local/offline), built-in managers (Apple Passwords, Google)
  - Cloud-synced vs. local-only tradeoffs
  - Protecting the manager itself: strong master passphrase plus 2FA
- **Making strong passphrases**
  - Diceware: random words from a wordlist using real dice
  - Length beats complexity rules
  - Only memorize a few: password manager, device unlock, primary email
- **Checking for breaches**
  - Have I Been Pwned: search and notifications
  - Change any reused passwords first, starting with email
- **Two-factor authentication, ranked**
  - SMS codes: better than nothing, vulnerable to SIM swapping and interception
  - Authenticator apps (TOTP): solid baseline, but still phishable
  - Push prompts: convenient, but vulnerable to "MFA fatigue" spamming
  - Hardware security keys (FIDO2/WebAuthn) and passkeys: phishing-resistant
  - Add a carrier account PIN or port-out lock to reduce SIM-swap risk
- **Passkeys explained**
  - What they are, and why they can't be phished or reused
  - Where they're stored and synced, and what that implies
  - Current rough edges: device lock-in, recovery
- **Account recovery planning**
  - Store backup codes somewhere safe and offline
  - Audit recovery email and phone number for every important account
  - Treat security questions as extra passwords: random answers stored in the manager
  - Google Advanced Protection Program for high-risk users
- **Your email is the master key**
  - Whoever controls your email can reset almost everything else
  - Secure it first and most strongly
- **Account audit checklist**
  - Delete old, unused accounts
  - Review active sessions and logged-in devices
  - Revoke third-party app access ("Sign in with Google/Facebook" connections)
  - Turn on login alerts
- **Shared organizational accounts**
  - Never paste shared passwords into group chats
  - Use password manager sharing or vaults
  - Have more than one admin, and document who has access
  - Offboarding: rotate credentials when people leave
- **Recognizing phishing**
  - Check the real domain, not the display name
  - Be wary of urgency, unexpected attachments and "verify your account" messages
  - Activist-specific lures: fake event invites, fake journalist requests, fake legal notices
  - Verify through a separate channel

## Bibliography

- National Institute of Standards and Technology. *SP 800-63B-4: Digital Identity Guidelines — Authentication and Authenticator Management*. July 2025. https://pages.nist.gov/800-63-4/
- Cybersecurity and Infrastructure Security Agency. "Implementing Phishing-Resistant MFA" (fact sheet). October 2022. https://www.cisa.gov/sites/default/files/publications/fact-sheet-implementing-phishing-resistant-mfa-508c.pdf
- Electronic Frontier Foundation. "EFF Dice-Generated Passphrases." https://www.eff.org/dice
- Electronic Frontier Foundation. *Surveillance Self-Defense*, "Creating Strong Passwords." https://ssd.eff.org/module/creating-strong-passwords
- Hunt, Troy. *Have I Been Pwned*. https://haveibeenpwned.com/
- FIDO Alliance. Passkeys overview. https://fidoalliance.org/passkeys/
- Google. Advanced Protection Program. https://landing.google.com/advancedprotection/
- Hulcoop, Adam, John Scott-Railton, Peter Tanchak, Matt Brooks, and Ron Deibert. "Tainted Leaks: Disinformation and Phishing with a Russian Nexus." Citizen Lab Research Report No. 92, University of Toronto, May 25, 2017. https://citizenlab.ca/2017/05/tainted-leaks-disinformation-phish/
- Front Line Defenders and Tactical Tech. *Security in a Box*, "Your Passwords" (includes password managers and 2FA). https://securityinabox.org/en/passwords/
