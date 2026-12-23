---
title: "Practical Cybersecurity for Activists, Part 2: Securing Your Devices"
date: 2026-12-23
draft: true
---

## Outline

- **Updates are the single most important step**
  - Most real-world compromises exploit known, already-patched bugs
  - Turn on automatic updates for the OS, browser and apps
  - Devices past end-of-life no longer get security patches. Know your phone's support window.
- **Lock screens**
  - Use a strong alphanumeric passcode, not a 4–6 digit PIN or a pattern
  - Biometrics vs. passcodes: convenience vs. legal compulsion (in the US, courts have been more willing to compel fingerprints and faces than passcodes, and it varies by jurisdiction)
  - Learn the quick-disable gesture for biometrics on iOS and Android ("lockdown")
  - Short auto-lock timeout. Hide sensitive notification content on the lock screen.
- **Full-disk encryption**
  - On by default on modern iPhones and most modern Android phones, as long as a passcode is set
  - Laptops: FileVault (macOS), BitLocker/Device Encryption (Windows; note recovery keys are often uploaded to your Microsoft account), LUKS (Linux)
  - Encryption protects a powered-off device far more than one that is powered on
- **Before First Unlock (BFU) vs. After First Unlock (AFU)**
  - Why rebooting or powering off before a risky situation matters
  - Inactivity auto-reboot features (recent iOS, GrapheneOS)
  - Forensic extraction tools used by police (Cellebrite, GrayKey) and what they rely on
- **App hygiene**
  - Delete apps you don't use
  - Audit permissions: location, microphone, camera, contacts, background activity
  - Avoid sideloading and sketchy app stores
  - Disable contact syncing to apps that don't need it
- **Spyware and stalkerware**
  - Stalkerware: commercial apps installed by someone with physical access, common in abusive relationships
  - Mercenary spyware (Pegasus, Predator): rare, expensive, targeted at journalists, dissidents and diaspora activists
  - Signs of compromise and their limits (most spyware is invisible)
  - Apple Lockdown Mode and Android Advanced Protection: who should use them
  - Amnesty's Mobile Verification Toolkit (MVT) and where to get help (Access Now helpline, Citizen Lab)
- **Backups**
  - Cloud backups are often *not* end-to-end encrypted by default and can be obtained with legal process
  - iCloud Advanced Data Protection, and Google's backup options
  - Encrypted local backups as an alternative
- **Computers**
  - Use a standard (non-admin) daily account
  - Keep browser extensions to a minimum (they can read everything)
  - Firmware and BIOS passwords, Secure Boot, and when they matter
- **Physical security and separation**
  - What happens when a device leaves your control: seizure, repair shops, borders
  - Separate devices for sensitive work. The realities and limits of "burner" phones (they are only as anonymous as how you buy, carry and use them).
- **Lost or stolen device plan**
  - Remote locate and wipe
  - Sign out of sessions and revoke tokens from another device
  - Rotate passwords for accounts that were logged in
  - Tell your group if shared chats or files were on it

## Bibliography

- Electronic Frontier Foundation. *Surveillance Self-Defense*, device guides for iOS, Android, macOS and Windows. https://ssd.eff.org/
- Front Line Defenders and Tactical Tech. *Security in a Box*, "Your Phones & Computers." https://securityinabox.org/en/phones-and-computers/
- Upturn. *Mass Extraction: The Widespread Power of U.S. Law Enforcement to Search Mobile Phones*. 2020. https://www.upturn.org/work/mass-extraction/
- Marczak, Bill, John Scott-Railton, Sarah McKune, Bahr Abdul Razzak, and Ron Deibert. "Hide and Seek: Tracking NSO Group's Pegasus Spyware to Operations in 45 Countries." Citizen Lab Research Report No. 113, University of Toronto, September 18, 2018. https://citizenlab.ca/2018/09/hide-and-seek-tracking-nso-groups-pegasus-spyware-to-operations-in-45-countries/
- Amnesty International Security Lab. *Mobile Verification Toolkit* (MVT). https://github.com/mvt-project/mvt
- Apple. "About Lockdown Mode." Apple Support. https://support.apple.com/en-us/105120
- Apple. "iCloud data security overview" (covers Advanced Data Protection). Apple Support. https://support.apple.com/en-us/102651
- GrapheneOS. Features overview and usage documentation. https://grapheneos.org/
- Coalition Against Stalkerware. https://stopstalkerware.org/
