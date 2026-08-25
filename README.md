# IT Intern Project: Password Policy Review & Security Enhancement

Welcome to the **Password Policy Review & Enhancement Project**. This project represents a comprehensive audit conducted by an IT Intern to evaluate an organization's legacy password controls, assess password strength using mathematical entropy and pattern matching scripts, and propose modern, NIST SP 800-63B compliant recommendations.

---

## 📁 Repository & Project Structure

| File | Description |
|---|---|
| 📄 [`README.md`](file:///C:/Users/Vishnu/.gemini/antigravity/scratch/password_policy_review/README.md) | Project overview, setup, execution instructions, and executive summary. |
| 📄 [`current_policy.md`](file:///C:/Users/Vishnu/.gemini/antigravity/scratch/password_policy_review/current_policy.md) | Analysis of the legacy password policy (8 chars, 90-day rotation, complexity rules). |
| 🐍 [`password_strength_assessment.py`](file:///C:/Users/Vishnu/.gemini/antigravity/scratch/password_policy_review/password_strength_assessment.py) | Python evaluator script calculating Shannon entropy, pattern checks, and NIST scoring. |
| 📄 [`assessment_report.md`](file:///C:/Users/Vishnu/.gemini/antigravity/scratch/password_policy_review/assessment_report.md) | Empirical strength test results analyzing common employee password choices. |
| 📄 [`improved_policy.md`](file:///C:/Users/Vishnu/.gemini/antigravity/scratch/password_policy_review/improved_policy.md) | Proposed modern enterprise password policy (15+ char passphrases, MFA, no forced rotation). |
| 📄 [`user_education_guide.md`](file:///C:/Users/Vishnu/.gemini/antigravity/scratch/password_policy_review/user_education_guide.md) | Security training document for staff on passphrases, password managers, and MFA safety. |

---

## 📊 Summary Comparison: Baseline vs. Improved Policy

```
+---------------------------+-----------------------------------+-----------------------------------+
| Feature                   | Legacy Policy (Current)           | Modern Policy (Proposed)          |
+---------------------------+-----------------------------------+-----------------------------------+
| Minimum Length            | 8 characters                      | 15+ characters (Passphrase focused)|
| Character Complexity      | Mandatory (Upper/Lower/Num/Sym)   | Removed (Length prioritized)      |
| Forced Password Expiration| Every 90 Days                     | None (Reset only upon compromise) |
| Multi-Factor Auth (MFA)   | Optional / C-Level only           | Mandatory across all accounts     |
| Password Manager          | Not provided                      | Enterprise provisioned & mandated |
| Breached Password Check   | None                              | Automatic screening (HIBP/Entra)  |
+---------------------------+-----------------------------------+-----------------------------------+
```

---

## ⚡ How to Run the Password Strength Evaluator Tool

You can run the included Python script locally to test password samples against Shannon entropy and NIST guidelines:

 http://localhost:5000 
### Prerequisites
- Python 3.x installed on your local machine.

### Command Execution
Run the script using Python:

```bash
python password_strength_assessment.py
```

### Sample Terminal Output:
```text
===========================================================================
      ORGANIZATIONAL PASSWORD STRENGTH & NIST ASSESSMENT REPORT      
===========================================================================
Password Sample                | Entropy    | Score  | Rating              
---------------------------------------------------------------------------
P@ssw0rd                       | 42.34 bits | 20     | CRITICAL / WEAK     
Company2023!                   | 60.65 bits | 35     | CRITICAL / WEAK     
qwerty12345                    | 39.51 bits | 0      | CRITICAL / WEAK     
Admin123$                      | 50.18 bits | 25     | CRITICAL / WEAK     
vN8#kL2$mQ9!                   | 78.61 bits | 75     | STRONG              
correct-horse-battery-staple   | 131.55 bits| 95     | VERY STRONG (Passphrase Level)
blue-elephants-fly-high-2026!  | 143.51 bits| 100    | VERY STRONG (Passphrase Level)
===========================================================================
```

---

## 🎯 Key Recommendations for Leadership

1. **Shift to Passphrases:** Transition employee requirements to 15+ character passphrases instead of complex 8-character strings.
2. **Stop Forced 90-Day Resets:** Eliminate periodic expiration to prevent predictable password tweaking (`Summer2026!` -> `Fall2026!`).
3. **Enforce MFA Organization-Wide:** Mandate Authenticator app or hardware token MFA for all logins.
4. **Deploy Password Managers:** Provide 1Password or Bitwarden to all staff members.
5. **Screen Breached Passwords:** Integrate API checks during password selection to block compromised credentials.

---

## 👨‍💻 Author
**IT Intern** — Information Technology Department  
*Recommendation report prepared for management review.*
