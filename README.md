# 🛡️ Active Directory Compromise — Case Study

> **Evidence-driven Active Directory security assessment demonstrating a complete attack path from initial domain enumeration to domain-level compromise in an authorized lab environment.**

---

## 📌 Executive Summary

This repository documents an **authorized Active Directory security assessment** in which multiple weaknesses were chained together to progress from unauthenticated domain enumeration to privileged domain access.

The assessment demonstrates how seemingly independent weaknesses — including excessive directory exposure, Kerberos misconfigurations, weak credentials, credential reuse, Active Directory permission relationships, and excessive replication privileges — can be combined into a complete domain compromise path.

The attack chain included:

**Network Discovery → SMB/LDAP Enumeration → AS-REP Roasting → Kerberoasting → Offline Credential Cracking → Credential Reuse → BloodHound Analysis → Targeted Kerberoasting → Authenticated Access → Privilege Escalation → DCSync → Pass-the-Hash → Domain Compromise**

The repository contains sanitized command evidence, screenshot-based proof, and a complete investigation report documenting the assessment.

---

## ⚠️ Authorization & Ethical Use

This project was conducted in a **controlled and authorized cybersecurity lab environment** for educational, research, and portfolio purposes.

No production infrastructure, third-party organization, or unauthorized system was targeted.

Sensitive information such as reusable passwords, credential material, and authentication hashes has been removed, redacted, or sanitized where appropriate before publication.

The techniques documented here should only be performed against systems you own or have explicit authorization to assess.

---

# 🎯 Assessment Objective

The objective of the assessment was to determine whether weaknesses within the Active Directory environment could be chained together to obtain increasingly privileged access.

The investigation focused on:

* Network and service discovery
* SMB enumeration
* LDAP enumeration
* Domain user discovery
* Kerberos security weaknesses
* AS-REP Roasting
* Kerberoasting
* Offline credential analysis
* Credential reuse
* Active Directory relationship analysis
* BloodHound attack-path discovery
* Targeted Kerberoasting
* Authenticated remote access
* Privilege escalation
* Directory replication abuse
* DCSync
* Pass-the-Hash authentication
* Verification of domain-level compromise

---

# 🔗 Attack Chain

```text
┌───────────────────────────────┐
│      Network Discovery        │
└───────────────┬───────────────┘
                │
                ▼
┌───────────────────────────────┐
│     SMB / LDAP Enumeration    │
└───────────────┬───────────────┘
                │
                ▼
┌───────────────────────────────┐
│        AS-REP Roasting        │
└───────────────┬───────────────┘
                │
                ▼
┌───────────────────────────────┐
│         Kerberoasting         │
│           Cody Roy            │
└───────────────┬───────────────┘
                │
                ▼
┌───────────────────────────────┐
│  Offline Credential Cracking  │
└───────────────┬───────────────┘
                │
                ▼
┌───────────────────────────────┐
│       Credential Reuse        │
└───────────────┬───────────────┘
                │
                ▼
┌───────────────────────────────┐
│      BloodHound Analysis      │
└───────────────┬───────────────┘
                │
                ▼
┌───────────────────────────────┐
│    Targeted Kerberoasting     │
│       Jerri Lancaster         │
└───────────────┬───────────────┘
                │
                ▼
┌───────────────────────────────┐
│ Authenticated Remote Access   │
└───────────────┬───────────────┘
                │
                ▼
┌───────────────────────────────┐
│     Privileged AD Access      │
└───────────────┬───────────────┘
                │
                ▼
┌───────────────────────────────┐
│            DCSync             │
└───────────────┬───────────────┘
                │
                ▼
┌───────────────────────────────┐
│        Pass-the-Hash          │
└───────────────┬───────────────┘
                │
                ▼
┌───────────────────────────────┐
│      DOMAIN COMPROMISE        │
└───────────────────────────────┘
```

---

# 🔍 Attack Methodology

## 01 — Network & Domain Discovery

The assessment began by identifying the target system, exposed services, and Active Directory-related infrastructure.

Enumeration revealed services associated with a Windows domain environment and provided the foundation for subsequent SMB, LDAP, and Kerberos analysis.

**Evidence:**

[View Network Discovery Command Evidence](evidence/command-outputs/01-network-discovery.txt)

---

## 02 — SMB & LDAP Enumeration

SMB and LDAP were used to gather information about the domain environment.

Enumeration exposed information useful for identifying:

* Domain users
* Account names
* Directory objects
* SMB information
* Potential authentication targets
* Kerberos attack candidates

**Evidence:**

[View SMB/LDAP Enumeration Evidence](evidence/command-outputs/02-smb-ldap-enumeration.txt)

[View Domain & SMB Enumeration Screenshot](evidence/screenshots/01-domain-and-smb-enumeration-proof.png)

[View LDAP User Enumeration Screenshot](evidence/screenshots/08-ldap-domain-user-enumeration-proof.png)

[View SMB RID Enumeration Screenshot](evidence/screenshots/09-smb-rid-user-enumeration-proof.png)

---

## 03 — AS-REP Roasting

Kerberos configuration was analyzed for accounts that could potentially be vulnerable to **AS-REP Roasting**.

AS-REP Roasting targets accounts configured without Kerberos pre-authentication, allowing authentication material to be requested for offline password analysis.

**Evidence:**

[View AS-REP Roasting Evidence](evidence/command-outputs/03-asrep-roasting.txt)

---

## 04 — Kerberoasting — Cody Roy

Service Principal Name enumeration identified a Kerberoastable account associated with **Cody Roy**.

A Kerberos service ticket was obtained and analyzed offline, demonstrating the risk created when service accounts use weak or crackable passwords.

**Evidence:**

[View Kerberoasting Evidence](evidence/command-outputs/04-kerberoasting-cody.txt)

[View Kerberoast Discovery Screenshot](evidence/screenshots/02-cody-roy-kerberoast-discovery-proof.png)

[View Offline Cracking Screenshot](evidence/screenshots/03-cody-roy-offline-cracking-proof.png)

---

## 05 — Credential Reuse & BloodHound Analysis

Recovered credentials provided authenticated visibility into the Active Directory environment.

BloodHound data was then used to analyze:

* Users
* Groups
* Sessions
* Privilege relationships
* Object permissions
* Potential attack paths

This demonstrated why compromised credentials must be evaluated not only for direct access, but also for the **Active Directory relationships they expose**.

**Evidence:**

[View Credential Reuse & BloodHound Evidence](evidence/command-outputs/05-credential-reuse-and-bloodhound.txt)

---

## 06 — Targeted Kerberoasting — Jerri Lancaster

Active Directory relationship analysis revealed an additional attack opportunity involving **Jerri Lancaster**.

A targeted Kerberoasting path was used to obtain Kerberos authentication material for offline analysis, enabling further progression through the environment.

**Evidence:**

[View Targeted Kerberoast Evidence](evidence/command-outputs/06-targeted-kerberoast-jerri.txt)

[View Targeted Kerberoast Screenshot](evidence/screenshots/04-jerri-lancaster-targeted-kerberoast-proof.png)

---

## 07 — Credential Discovery

Further investigation resulted in the discovery of additional credential material.

This demonstrated the danger of insecure credential storage and how one compromised account can provide the information necessary to reach another security boundary.

**Evidence:**

[View Credential Discovery Evidence](evidence/command-outputs/07-plaintext-credential-discovery.txt)

---

## 08 — Privileged Access & DCSync

The compromised privilege path eventually provided access capable of abusing Active Directory replication functionality.

A **DCSync** operation demonstrates one of the most serious Active Directory compromise scenarios because an account with sufficient directory replication rights can request credential data through domain replication mechanisms.

At this point, the compromise had progressed beyond an individual user account into a domain-level security failure.

**Evidence:**

[View Privileged Access & DCSync Evidence](evidence/command-outputs/08-privileged-access-and-dcsync.txt)

[View Authenticated Access Screenshot](evidence/screenshots/05-authenticated-rdp-access-proof.png)

---

## 09 — Pass-the-Hash & Domain Compromise

Recovered privileged authentication material was used to demonstrate **Pass-the-Hash authentication**.

Rather than requiring the original plaintext password, NTLM authentication material can potentially be used directly where the environment permits NTLM-based authentication.

Successful privileged authentication provided final confirmation that the attack chain had reached **domain compromise**.

**Evidence:**

[View Pass-the-Hash Evidence](evidence/command-outputs/09-pass-the-hash-domain-compromise.txt)

[View Administrator Pass-the-Hash Proof](evidence/screenshots/06-administrator-pass-the-hash-shell-proof.png)

[View Final Domain Compromise Proof](evidence/screenshots/07-domain-compromise-final-objective-proof.png)

---

# 🚨 Key Security Findings

| Finding                                               | Severity | Security Impact                                     |
| ----------------------------------------------------- | -------- | --------------------------------------------------- |
| Excessive unauthenticated domain information exposure | Medium   | Assists attacker reconnaissance                     |
| Kerberos pre-authentication weakness                  | High     | Enables AS-REP Roasting                             |
| Kerberoastable service account                        | High     | Enables offline password attacks                    |
| Weak/crackable credentials                            | High     | Converts Kerberos exposure into account compromise  |
| Credential reuse                                      | High     | Allows lateral movement between security boundaries |
| Dangerous Active Directory permission relationships   | Critical | Creates privilege escalation paths                  |
| Insecure credential exposure                          | Critical | Enables further account compromise                  |
| Excessive directory replication privileges            | Critical | Enables DCSync                                      |
| NTLM credential material usable for authentication    | Critical | Enables Pass-the-Hash                               |
| Chained Active Directory weaknesses                   | Critical | Results in complete domain compromise               |

---

# 🧠 MITRE ATT&CK Mapping

The assessment demonstrates techniques associated with several MITRE ATT&CK categories.

| Technique | Description                                      |
| --------- | ------------------------------------------------ |
| T1087.002 | Account Discovery: Domain Account                |
| T1018     | Remote System Discovery                          |
| T1046     | Network Service Discovery                        |
| T1069.002 | Permission Groups Discovery: Domain Groups       |
| T1558.003 | Steal or Forge Kerberos Tickets: Kerberoasting   |
| T1558.004 | Steal or Forge Kerberos Tickets: AS-REP Roasting |
| T1110.002 | Password Cracking                                |
| T1078     | Valid Accounts                                   |
| T1003     | OS Credential Dumping                            |
| T1003.006 | DCSync                                           |
| T1550.002 | Pass the Hash                                    |
| T1021     | Remote Services                                  |

> MITRE mappings describe the behaviors demonstrated during the assessment and are provided for defensive analysis and attack-path documentation.

---

# 🛠️ Tools Used

The assessment involved tools and technologies commonly used during Active Directory security testing and attack-path analysis, including:

* **Nmap / RustScan** — network and service discovery
* **LDAP enumeration tooling** — directory enumeration
* **SMB enumeration tooling** — SMB and domain discovery
* **Impacket** — Kerberos and Active Directory security testing
* **GetNPUsers** — AS-REP Roast assessment
* **GetUserSPNs** — Kerberoast assessment
* **Hashcat** — offline credential analysis
* **BloodHound** — Active Directory relationship and attack-path analysis
* **Neo4j** — graph data backend
* **Remote administration tooling** — authenticated access verification
* **PowerShell** — Windows/Active Directory interaction
* **Git & GitHub** — evidence management and case-study publication

---

# 📂 Evidence

The repository contains two complementary evidence layers.

## 🖥️ Command Evidence

Sanitized command outputs documenting the technical attack progression:

➡️ **[Browse Command Evidence](evidence/command-outputs/)**

Evidence summary:

➡️ **[View Evidence Summary](evidence/command-outputs/10-evidence-summary.txt)**

---

## 📸 Screenshot Evidence

Visual evidence demonstrating key stages and successful security-impact verification:

➡️ **[Browse Screenshot Evidence](evidence/screenshots/)**

Screenshot index:

➡️ **[View Screenshot Evidence Index](evidence/screenshots/README.md)**

---

# 📄 Full Investigation Report

The complete case-study report contains the detailed methodology, evidence, attack progression, security impact, and defensive recommendations.

### ➡️ [View / Download the Full Active Directory Compromise Report](report/Active-Directory-Compromise-Case-Study-Report.pdf)

---

# 🛡️ Defensive Recommendations

The attack path demonstrates why Active Directory security must be approached as a system rather than as a collection of individual accounts.

Recommended controls include:

### Kerberos Hardening

* Require Kerberos pre-authentication wherever possible.
* Review accounts configured with `Do not require Kerberos preauthentication`.
* Audit accounts with Service Principal Names.
* Use long, randomly generated service-account passwords.
* Prefer Group Managed Service Accounts (gMSAs) where appropriate.

### Credential Security

* Enforce strong password policies.
* Prevent password reuse across accounts.
* Remove plaintext credentials from scripts, files, notes, and configuration artifacts.
* Rotate credentials immediately following suspected compromise.
* Use privileged accounts only for administrative activities.

### Active Directory Permissions

* Regularly audit ACLs and delegated permissions.
* Identify unexpected privilege relationships.
* Review membership of privileged groups.
* Restrict replication permissions to accounts that genuinely require them.
* Monitor changes to sensitive directory permissions.

### DCSync Detection

Monitor for unexpected use of directory replication rights, particularly:

* `DS-Replication-Get-Changes`
* `DS-Replication-Get-Changes-All`
* `DS-Replication-Get-Changes-In-Filtered-Set`

Replication activity originating from systems that are not expected domain controllers should receive additional scrutiny.

### NTLM Hardening

* Reduce NTLM usage where operationally possible.
* Prefer Kerberos authentication.
* Restrict administrative authentication paths.
* Use Windows Defender Credential Guard where supported.
* Apply administrative tiering and privileged-access controls.

### Monitoring

Security teams should monitor for:

* Unusual Kerberos ticket requests
* Abnormal SPN queries
* AS-REP Roast indicators
* Large-scale LDAP enumeration
* Suspicious SMB enumeration
* Unusual privileged logons
* Directory replication requests
* Lateral movement
* Authentication using privileged accounts from unexpected hosts

---

# 📁 Repository Structure

```text
Active-Directory-Compromise-Case-Study/
│
├── evidence/
│   │
│   ├── command-outputs/
│   │   ├── 01-network-discovery.txt
│   │   ├── 02-smb-ldap-enumeration.txt
│   │   ├── 03-asrep-roasting.txt
│   │   ├── 04-kerberoasting-cody.txt
│   │   ├── 05-credential-reuse-and-bloodhound.txt
│   │   ├── 06-targeted-kerberoast-jerri.txt
│   │   ├── 07-plaintext-credential-discovery.txt
│   │   ├── 08-privileged-access-and-dcsync.txt
│   │   ├── 09-pass-the-hash-domain-compromise.txt
│   │   └── 10-evidence-summary.txt
│   │
│   └── screenshots/
│       ├── 01-domain-and-smb-enumeration-proof.png
│       ├── 02-cody-roy-kerberoast-discovery-proof.png
│       ├── 03-cody-roy-offline-cracking-proof.png
│       ├── 04-jerri-lancaster-targeted-kerberoast-proof.png
│       ├── 05-authenticated-rdp-access-proof.png
│       ├── 06-administrator-pass-the-hash-shell-proof.png
│       ├── 07-domain-compromise-final-objective-proof.png
│       ├── 08-ldap-domain-user-enumeration-proof.png
│       ├── 09-smb-rid-user-enumeration-proof.png
│       ├── 10-evidence-artifact-inventory-proof.png
│       └── README.md
│
├── report/
│   └── Active-Directory-Compromise-Case-Study-Report.pdf
│
├── README.md
├── LICENSE
└── .gitignore
```

---

# 💡 Skills Demonstrated

This case study demonstrates practical experience with:

* Active Directory security assessment
* Windows domain enumeration
* SMB and LDAP enumeration
* Kerberos security testing
* AS-REP Roasting
* Kerberoasting
* Password-security analysis
* Active Directory ACL analysis
* BloodHound attack-path analysis
* Credential exposure investigation
* Privilege escalation analysis
* DCSync security impact
* Pass-the-Hash
* Lateral movement analysis
* Evidence collection
* Evidence sanitization
* Security reporting
* MITRE ATT&CK mapping
* Remediation development
* Git-based technical documentation

---

# 👨‍💻 Author

**Subodh "Po1son" Sohani**

Cybersecurity | VAPT | Penetration Testing | Active Directory Security | SOC | Python

🌐 **GitHub:**
https://github.com/Subodhsohani001

🔗 **LinkedIn:**
https://www.linkedin.com/in/subodh-sohani/

🚩 **TryHackMe:**
https://tryhackme.com/p/po1son01

---

## ⭐ About This Repository

This repository is intended to demonstrate not only the ability to identify and exploit security weaknesses in an authorized environment, but also the ability to:

**collect evidence → validate impact → document the attack chain → map attacker behavior → recommend defensive controls.**

If you found this case study useful, consider giving the repository a ⭐.
