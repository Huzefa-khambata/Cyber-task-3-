# Cyber-task-3-
# Basic Vulnerability Scan – Task 3

Objective
Perform a basic vulnerability scan on my personal computer using a free vulnerability scanner to identify common security issues.

Tools Used
- **Nessus Essentials** (Free edition by Tenable)  
  OR  
- **OpenVAS Community Edition**

Steps Taken
1. Installed **Nessus Essentials** on my system.
2. Registered for the free activation key from Tenable.
3. Configured scan target:
   - Local machine IP address (`127.0.0.1` or actual LAN IP).
4. Launched a **Full Vulnerability Scan** profile.
5. Waited for the scan to finish (approx. 50 minutes).
6. Exported the results in PDF format.
7. Analyzed the vulnerabilities and noted:
   - **Severity levels** (Critical, High, Medium, Low, Info).
   - Potential impact.
8. Researched basic mitigations for the top issues.
9. Took screenshots of scan setup, progress, and results.

Key Findings (Example – Replace with Your Results)
| Severity | Vulnerability Example                     | Description                                     | Mitigation Idea |
|----------|--------------------------------------------|-------------------------------------------------|-----------------|
| High     | Outdated OpenSSL version                   | Vulnerable to CVE-2023-0286 (DoS vulnerability) | Update OpenSSL to latest patch |
| Medium   | SMBv1 Protocol Enabled                     | SMBv1 has known exploits                        | Disable SMBv1 in Windows Features |
| Medium   | Insecure HTTP Service Detected             | No encryption, possible sniffing                | Use HTTPS / TLS |

Lessons Learned
- Vulnerability scanning is a proactive step to identify potential risks.
- Many issues can be fixed through software updates and configuration changes.
- Understanding CVSS helps prioritize remediation.

