---
title: "Practical Cybersecurity for Activists, Part 5: Browsing, Metadata, and Anonymity"
date: 2026-12-23
draft: true
---

## Outline

- **Why metadata matters**
  - Metadata can reveal relationships, routines, religion, health and political activity without any message content
  - Michael Hayden's "We kill people based on metadata" (2014) as a framing example
- **How you're tracked online**
  - Cookies and third-party trackers
  - Browser fingerprinting
  - Mobile advertising IDs and SDKs embedded in apps
  - Data brokers that aggregate and resell all of it, including to police, who sometimes buy location data instead of getting a warrant
- **Browsers**
  - Firefox with hardened settings, Brave, Safari's tracking protections
  - Content blockers (uBlock Origin)
  - Separate browser profiles or containers for different identities
  - Private/incognito mode: what it does (local history) and what it doesn't (network-level privacy)
- **VPNs**
  - What they do: hide your traffic from your local network and ISP, and change your apparent IP
  - What they don't do: make you anonymous, or protect you from the VPN provider or from logged-in accounts
  - Choosing one: audits, jurisdiction, payment options. Avoid free VPNs.
  - VPNs move trust from your ISP to the VPN company. They don't remove the need for trust.
- **Tor**
  - How onion routing works, in brief
  - When to use Tor Browser: researching sensitive topics, accessing blocked sites, protecting your location
  - Limitations: speed, blocking by some sites, user mistakes (logging into personal accounts)
  - Onion services
  - Tails as an amnesic operating system for high-risk work
- **DNS and search**
  - Encrypted DNS (DoH/DoT)
  - Privacy-respecting search engines
- **Photo and file metadata**
  - EXIF data: GPS coordinates, device model, timestamps
  - Visual metadata: faces, tattoos, distinctive clothing, street signs, reflections
  - Tools: Signal's blur feature, metadata scrubbers, screenshots as a crude strip
  - Document metadata: author names in PDFs and Office files
- **Compartmentalization**
  - Separating activist identity from personal identity when needed
  - Pseudonyms: rules for keeping them separate (different email, phone, browser, writing style, posting times)
  - Cross-contamination mistakes that link identities
- **Location data**
  - Phone location permissions and history settings
  - Reset or delete your advertising ID
  - Geofence warrants and keyword warrants: how they work and the current legal landscape
- **Social media**
  - Public by default, scraped constantly
  - Facial recognition from scraped photos (Clearview AI)
  - Audit privacy settings, follower lists and tagged photos

## Bibliography

- Electronic Frontier Foundation. *Cover Your Tracks* (browser fingerprinting test). https://coveryourtracks.eff.org/
- Electronic Frontier Foundation. "Inside Fog Data Science, the Secretive Company Selling Mass Surveillance to Local Police." *Deeplinks*, August 31, 2022. https://www.eff.org/deeplinks/2022/08/inside-fog-data-science-secretive-company-selling-mass-surveillance-local-police
- Electronic Frontier Foundation. *Atlas of Surveillance*. https://atlasofsurveillance.org/
- The Tor Project. Support and Tor Browser documentation. https://support.torproject.org/
- Tails. Documentation. https://tails.net/
- Schneier, Bruce. *Data and Goliath: The Hidden Battles to Collect Your Data and Control Your World*. W. W. Norton, 2015.
- Zuboff, Shoshana. *The Age of Surveillance Capitalism*. PublicAffairs, 2019.
- Hill, Kashmir. *Your Face Belongs to Us: A Secretive Startup's Quest to End Privacy as We Know It*. Random House, 2023. (The 2024 paperback is subtitled *A Tale of AI, a Secretive Startup, and the End of Privacy*.)
- Privacy Guides. Tool recommendations and knowledge base. https://www.privacyguides.org/
