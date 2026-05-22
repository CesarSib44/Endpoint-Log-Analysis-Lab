\# Authentication & Process Activity Analysis  
\#\#\# Windows Security Log — Brute-Force Attack & Post-Exploitation Detection

\---

\#\# Overview

This project presents a hands-on cybersecurity investigation into a real-world attack sequence captured through **\*\*Windows Security Event Logs\*\***. The analysis walks through the full attack lifecycle. It starts from initial credential-based intrusion to post-exploitation activity. I am demonstrating the ability to detect, correlate, and respond to threats using native Windows logging capabilities.

\---

\#\# What Was Investigated

A suspicious pattern of authentication failures was identified in the Windows Security Log, which upon deeper investigation revealed a complete brute-force attack followed by successful compromise and obfuscated code execution.

The investigation covered three key Windows Security Event IDs:

| Event ID | Description | Significance |  
|----------|-------------|--------------|  
| \`4625\` | Failed Login | Multiple rapid failures targeting \`Administrator\` |  
| \`4624\` | Successful Login | Confirmed account compromise after brute\-force |  
| \`4688\` | Process Creation | Obfuscated PowerShell execution post\-compromise |

\---

\#\# Attack Chain Reconstructed

\`\`\`  
\[Brute-Force Attempts\]        \[Account Compromise\]        \[Payload Execution\]  
 Event ID 4625          \--\>     Event ID 4624         \--\>   Event ID 4688  
(x multiple failures)         (Successful login)          (powershell.exe \-EncodedCommand)  
\`\`\`

1\. **\*\*Brute-Force Detection\*\*** — Multiple \`Event ID 4625\` failures were recorded in rapid succession against the \`Administrator\` account via Network Logon (Type 3), with SubStatus code \`0xc000006a\` confirming a valid username was targeted with incorrect passwords.

2\. **\*\*Confirmed Compromise\*\*** — A successful \`Event ID 4624\` logon was observed immediately after the failed attempts, confirming the attack succeeded.

3\. **\*\*Post-Exploitation Activity\*\*** — \`Event ID 4688\` revealed the creation of a \`powershell.exe\` process using the \`-EncodedCommand\` flag. Decoding the payload exposed the use of **\*\*Invoke-Expression (IEX)\*\*** — a technique strongly associated with fileless malware and living-off-the-land (LotL) attacks.

\---

\#\# Skills Demonstrated

\- **\*\*Windows Event Log Analysis\*\*** — Parsing and correlating native Windows Security logs to reconstruct an attack timeline  
\- **\*\*Threat Detection\*\*** — Identifying brute-force patterns through authentication failure codes and logon types  
\- **\*\*NTLM Authentication Knowledge\*\*** — Interpreting SubStatus codes (\`0xc000006a\`, \`0xc000006d\`) and Logon Types to characterize attack vectors  
\- **\*\*PowerShell Obfuscation Detection\*\*** — Recognizing and decoding \`-EncodedCommand\` payloads; identifying \`IEX\` as an indicator of compromise  
\- **\*\*Fileless Malware Awareness\*\*** — Understanding living-off-the-land (LotL) techniques where attackers abuse built-in OS tools  
\- **\*\*Incident Analysis & Reporting\*\*** — Structuring findings into a clear, professional security report with actionable recommendations

\---

\#\# Key Findings

\- The attacker performed a remote brute-force attack over the network (NTLM, Logon Type 3\) against the built-in \`Administrator\` account  
\- The attack was successful — a valid password was eventually discovered  
\- Immediately following compromise, the attacker executed a Base64-encoded PowerShell command using \`IEX\`, a hallmark of post-exploitation frameworks and fileless malware delivery  
\- The entire attack sequence was captured and traceable through Windows native logging alone

\---

\#\# Recommendations Produced

\- Enforce account lockout policies after a defined threshold of failed login attempts  
\- Alert on successful logins (4624) following clusters of failures (4625) as a correlated detection rule  
\- Restrict or disable remote network logon for the built-in Administrator account  
\- Monitor PowerShell process creation with \`-EncodedCommand\` or \`IEX\` usage as high-priority indicators

\---

\#\# Tools & Environment

\- **\*\*Platform:\*\*** Windows (Security Event Log)  
\- **\*\*Log Source:\*\*** Windows Event Viewer  
\- **\*\*Key Artifacts:\*\*** Event IDs 4625, 4624, 4688  
\- **\*\*Techniques Identified:\*\*** Brute-Force (T1110), Valid Accounts (T1078), PowerShell (T1059.001), Obfuscated Files/Information (T1027)

\---

\#\# MITRE ATT\&CK Mapping

| Tactic | Technique | ID |  
|--------|-----------|----|  
| Credential Access | Brute Force | T1110 |  
| Defense Evasion / Persistence | Valid Accounts | T1078 |  
| Execution | PowerShell | T1059.001 |  
| Defense Evasion | Obfuscated Files or Information | T1027 |

\---

\#\# About This Project

This analysis was conducted as part of a personal cybersecurity portfolio to practice/demonstrate practical blue team skills — specifically the ability to investigate a Windows-based intrusion from raw logs through to a complete incident report.

