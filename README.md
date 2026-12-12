# Write-ups

Write-ups and reports from my ethical hacking practice. They document how I enumerate, exploit and validate vulnerabilities, and how I report them.

Everything here was done in controlled lab or CTF environments (intentionally vulnerable machines). None of it is client work.

## Contents

| File | Environment | What it covers |
| --- | --- | --- |
| [Penetration_Testing_Report.pdf](Penetration_Testing_Report.pdf) | Virtual small-office lab (VMware) | Black-box pentest report: SQL injection, exposed SMB share leading to RCE, EternalBlue (MS17-010), post-exploitation and recommendations |
| [THMInclude.md](THMInclude.md) | TryHackMe: Include | Prototype pollution, SSRF, local file inclusion, credential attack over SSH |
| [VulnHubMrRobot.md](VulnHubMrRobot.md) | VulnHub: Mr. Robot | WordPress username enumeration, Hydra brute force, reverse shell via theme editor, SUID Nmap privilege escalation |

## About the pentest report

The assessment was carried out and the report written on 29 July 2025, at an early stage of my learning.

**Revised December 2026:** corrected the subnet references, the CVE reference, the Metasploit payload and the tools list. The findings, methodology and results are unchanged. The earlier version is available in the commit history.

## Related

- Pentest methodology notes: [OffensiveSecurityPlaybook](https://github.com/lakshaytondwal/OffensiveSecurityPlaybook)
- TryHackMe profile: [lakshaytondwal](https://tryhackme.com/p/lakshaytondwal)
