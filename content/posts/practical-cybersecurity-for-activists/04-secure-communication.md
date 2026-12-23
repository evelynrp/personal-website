---
title: "Practical Cybersecurity for Activists, Part 4: Secure Communication"
date: 2026-12-23
draft: true
---

## Outline

- **Key concepts**
  - Encryption in transit vs. end-to-end encryption (E2EE): who holds the keys
  - Content vs. metadata: who talked to whom, when, from where, how often
  - Endpoint security: encryption doesn't help if the phone at either end is compromised or unlocked
- **Signal as the default recommendation**
  - E2EE for messages, calls and groups by default
  - Minimal metadata retention (what Signal has disclosed in response to subpoenas)
  - Usernames, and hiding your phone number
  - Disappearing messages: set sensible defaults per chat
  - Safety numbers: verifying contacts
  - Registration lock PIN
  - Group links, admin controls and approving new members
- **How other tools compare**
  - WhatsApp: same encryption protocol, but metadata goes to Meta, and backups may not be E2EE
  - Telegram: not E2EE by default, and group chats are never E2EE
  - iMessage and RCS: E2EE in some configurations, with platform and fallback caveats
  - Matrix and XMPP: federated and self-hostable. E2EE availability, defaults and metadata exposure vary by server and client.
  - Facebook Messenger, Instagram and Discord: assume the platform can read or hand over content and metadata
- **Email**
  - Fundamentally hard to secure: subject lines, recipients and headers are exposed
  - PGP: strong in theory, painful in practice, easy to get wrong
  - Proton Mail and Tuta: what they protect and what they don't (e.g., IP logging under legal order)
  - Use email for logistics, not sensitive planning
- **The limits of disappearing messages**
  - They don't stop screenshots, photos of screens or bad actors in the chat
  - They mainly help with device seizure and later leaks
- **Group chat hygiene**
  - Keep chats small and purpose-specific
  - Separate chats by sensitivity level (public announcements vs. core planning)
  - Vet new members, and remove inactive or departed members promptly
  - Assign multiple admins
  - Assume anything posted could end up public or in a courtroom
- **Voice and video calls**
  - Signal calls, Jitsi, and self-hosted options
  - Zoom and Google Meet tradeoffs for large public meetings
- **When to skip tech entirely**
  - In-person conversations for the most sensitive topics
  - Leaving phones in another room (and why that's not paranoia)
- **Documentation vs. security**
  - The tension between preserving movement history and protecting participants
  - Deliberate retention policies: what to keep, where, and for how long

## Bibliography

- Signal. "Keep Your Phone Number Private with Signal Usernames." *Signal Blog*, February 2024. https://signal.org/blog/phone-number-privacy-usernames/
- Signal. "Phone Number Privacy and Usernames." Signal Support. https://support.signal.org/hc/en-us/articles/6712070553754-Phone-Number-Privacy-and-Usernames
- Signal. Published responses to government requests. https://signal.org/bigbrother/
- Electronic Frontier Foundation. *Surveillance Self-Defense*, "Communicating With Others." https://ssd.eff.org/module/communicating-others
- Freedom of the Press Foundation. Digital security guides. https://freedom.press/
- Unger, Nik, Sergej Dechand, Joseph Bonneau, Sascha Fahl, Henning Perl, Ian Goldberg, and Matthew Smith. "SoK: Secure Messaging." *2015 IEEE Symposium on Security and Privacy*, 232–249. https://doi.org/10.1109/SP.2015.22
- Ermoshina, Ksenia, Francesca Musiani, and Harry Halpin. "End-to-End Encrypted Messaging Protocols: An Overview." *Internet Science: INSCI 2016*, Lecture Notes in Computer Science 9934, 244–254. Springer, 2016. https://doi.org/10.1007/978-3-319-45982-0_22
- Green, Matthew. "What's the Matter with PGP?" *A Few Thoughts on Cryptographic Engineering*, August 13, 2014. https://blog.cryptographyengineering.com/2014/08/13/whats-matter-with-pgp/
- Front Line Defenders and Tactical Tech. *Security in a Box*, "Your Communication." https://securityinabox.org/en/communication/
