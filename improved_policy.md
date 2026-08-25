# Modernized Enterprise Password & Authentication Policy

**Document Version:** 2.0 (Proposed / Improved)  
**Effective Date:** Target Q3 2026  
**Standards Alignment:** NIST SP 800-63B (Digital Identity Guidelines), CIS Controls v8 (Control 5.2 & 6.3)  
**Applies To:** All Employees, System Administrators, Contractors, and Third-Party Accounts  

---

## 1. Core Principles
The goal of this policy is to maximize account defense against credential stuffing, phishing, and brute-force attacks while minimizing cognitive load and password fatigue on users.

---

## 2. Policy Specifications

### A. Minimum Length & Passphrase Guidance
* **Standard User Accounts:** Minimum **15 characters**. Passphrases consisting of 4 or more random words (e.g., `purple-coffee-running-river`) are strongly recommended.
* **Privileged / Admin Accounts:** Minimum **20 characters**.
* **Maximum Length:** System must support up to **64+ characters** and allow spaces and all ASCII/Unicode symbols.

### B. Complexity & Composition
* **No Mandatory Character Composition Rules:** Mandatory requirements for uppercase, numbers, or special characters are **eliminated**.
* Users are free to use any combination of printable characters, spaces, and emojis.

### C. Password Expiration & Rotation
* **No Arbitrary Expiration:** Passwords shall **NOT** expire every 30, 60, or 90 days.
* **Force Reset Only Upon Compromise:** Password changes are required **only** when there is evidence of account compromise or a confirmed security incident.

### D. Compromised Credentials Screening
* The organization's identity provider (e.g., Entra ID / Okta / Active Directory) must automatically evaluate new passwords against a database of known breached credentials (e.g., HaveIBeenPwned / Dark Web threat intelligence feeds) during password set or reset.

### E. Multi-Factor Authentication (MFA) Mandate
* **Mandatory Enrolment:** MFA is **strictly required** for all staff accessing corporate email, VPNs, cloud applications, and internal tools.
* **Allowed MFA Methods:** FIDO2 / WebAuthn Hardware Security Keys (YubiKey), Time-based One-Time Passwords (TOTP via Authenticator App).
* **Prohibited MFA Methods:** SMS or Voice Call OTP (due to SIM swapping risks). Number matching enabled for Push notifications to prevent MFA prompt fatigue.

### F. Enterprise Password Manager Provisioning
* All employees will be provisioned a corporate license for an approved Password Manager (e.g., 1Password / Bitwarden).
* Storing credentials in plain text, spreadsheets, web browsers, or physical sticky notes is strictly prohibited.

### G. Account Lockout & Rate Limiting
* Accounts will lock temporarily after **10 consecutive invalid attempts** within a 10-minute window, requiring CAPTCHA / admin unlock or smart rate-limiting to prevent Denial of Service (DoS) attacks.
