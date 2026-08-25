# Existing Organizational Password Policy (Baseline / Legacy)

**Document Version:** 1.0 (Legacy Baseline)  
**Target Audience:** All Employees & Systems Accounts  
**Owner:** IT Department  

---

## 1. Overview
This document outlines the existing password policy enforced across user workstations, email accounts, and internal services within the organization.

---

## 2. Current Policy Parameters

| Parameter | Existing Requirement | Evaluation Status |
|---|---|---|
| **Minimum Length** | 8 characters | ⚠️ **Inadequate** (Brute-forceable in seconds) |
| **Complexity Requirements** | At least 3 of 4 categories: uppercase, lowercase, numbers, special characters | ⚠️ **Counterproductive** (Leads to predictable sub patterns like `P@ssw0rd1!`) |
| **Password Expiration / Rotation** | Required every 90 days | ❌ **High Risk** (Causes incremental edits like `CompanyJan2026!` -> `CompanyApr2026!`) |
| **Password History / Reuse** | Cannot reuse the last 4 passwords | ⚠️ **Weak** (Easily bypassed by cycling) |
| **Account Lockout Threshold** | Lock account after 5 failed attempts for 15 minutes | ⚠️ **Moderate** (Mitigates online guessing, vulnerable to slow attacks) |
| **Multi-Factor Authentication (MFA)** | Optional / Only enforced for C-Level executives | ❌ **Critical Gap** (Exposes organization to credential stuffing & phishing) |
| **Breached Password Screening** | None | ❌ **Critical Gap** (Allows leaked/compromised passwords) |
| **Password Manager Usage** | Not standardized or supported | ❌ **High Risk** (Users write passwords on stickies or save in text files) |

---

## 3. Recognized Security Flaws & Vulnerabilities

1. **Short Minimum Length (8 Chars):** Modern GPU-accelerated hashing tools (e.g., Hashcat) can crack an 8-character password across standard character sets in under a few hours/minutes depending on hashing algorithm.
2. **Forced Periodic Rotation (90 Days):** NIST SP 800-63B guidelines highlight that mandatory periodic password changes encourage users to select predictable variations of existing passwords rather than stronger unique ones.
3. **Complex Character Rules Over Length:** Standard complexity rules incentivize "l33tspeak" substitutions (e.g., `@` for `a`, `1` for `i`, `!` at the end) which automated cracking dictionaries account for immediately.
4. **Lack of MFA:** Passwords alone remain single points of failure. Compromised credentials directly yield unauthorized access.
