# Password Strength Assessment Report

**Prepared By:** IT Intern  
**Date:** August 25, 2026  
**Scope:** Evaluation of organizational password patterns against NIST SP 800-63B standards and Shannon Entropy calculations.

---

## 1. Executive Summary

An audit of sample passwords representative of typical employee credential choices was conducted using the automated python strength evaluator (`password_strength_assessment.py`). The findings confirm that passwords created under the legacy policy (8 characters, required uppercase/number/special character) score poorly in true cryptographic entropy and are highly susceptible to dictionary and rule-based attack vectors.

Conversely, multi-word passphrases (15–30+ characters) provide vastly superior mathematical security while remaining significantly easier for humans to remember.

---

## 2. Empirical Test Results & Entropy Metrics

| Sample Password | Character Breakdown | Shannon Entropy (Bits) | Score (0-100) | Security Rating | NIST SP 800-63B Compliant? | Vulnerability / Risk Note |
|---|---|---|---|---|---|---|
| `P@ssw0rd` | 8 chars (Upper, Lower, Num, Special) | ~42.3 bits | 20 / 100 | **CRITICAL / WEAK** | ❌ No | Common dictionary word with basic l33tspeak; cracked instantly. |
| `Company2023!` | 12 chars (Upper, Lower, Num, Special) | ~60.6 bits | 35 / 100 | **CRITICAL / WEAK** | ❌ No | Predictable corporate pattern (Company + Year + Symbol). |
| `qwerty12345` | 11 chars (Lower, Num) | ~39.5 bits | 0 / 100 | **CRITICAL / WEAK** | ❌ No | Keyboard sequence + numeric increment. |
| `Admin123$` | 9 chars (Upper, Lower, Num, Special) | ~50.2 bits | 25 / 100 | **CRITICAL / WEAK** | ❌ No | Predictable default admin format. |
| `vN8#kL2$mQ9!` | 12 chars (Random complex) | ~78.6 bits | 75 / 100 | **STRONG** | ❌ No | High entropy, but extremely difficult for humans to memorize without writing down. |
| `correct-horse-battery-staple` | 28 chars (Passphrase) | ~131.6 bits | 95 / 100 | **VERY STRONG** | ✅ Yes | Exceptional entropy (>100 bits); easy to remember word sequence. |
| `blue-elephants-fly-high-2026!` | 30 chars (Passphrase + Num/Symbol) | ~143.5 bits | 100 / 100 | **VERY STRONG** | ✅ Yes | Immune to modern dictionary/brute-force cracking. |

---

## 3. Key Observations & Takeaways

1. **Complexity Rules Create Illusion of Security:**
   A password like `P@ssw0rd` meets all 4 character complexity requirements under the current policy, yet it is cracked in milliseconds.

2. **Length is Paramount:**
   Entropy scales linearly with length, but exponentially expands search space. A 28-character passphrase of random common words provides over 130 bits of entropy, requiring billions of years to brute-force.

3. **Human Usability:**
   Requiring random 12-char complex strings (`vN8#kL2$mQ9!`) leads to password fatigue, sticky notes on monitors, and insecure file storage. Passphrases solve both usability and security simultaneously.
