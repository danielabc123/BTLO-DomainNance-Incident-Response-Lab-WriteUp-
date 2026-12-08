# 🛡️ BTLO DomainNance Writeup: Active Directory Incident Response

This is my full incident response writeup for the BTLO DomainNance lab. 

I investigated a simulated breach where an attacker gained initial access through a web server and escalated to full Domain Admin compromise. I used Wireshark to analyze the network traffic and Splunk to hunt through the Windows Event Logs.

## 🎯 The Attack Chain

| Phase | What Happened | Tools Used |
| :--- | :--- | :--- |
| **Initial Access** | Attacker exploited a DVWA command injection vulnerability | Wireshark |
| **Credential Access** | Found hidden cleartext credentials in a file | Wireshark |
| **Lateral Movement** | Used RDP to log into an internal workstation | Splunk |
| **Execution** | Downloaded and ran Mimikatz to dump passwords | Splunk |
| **Defense Evasion** | Masked a malicious binary as svch0st.exe | Splunk |
| **Domain Compromise** | Forged a Golden Ticket using the KRBTGT hash | Splunk |

## 🧠 MITRE ATT&CK Mapping

Here are the main techniques the attacker used during this breach:

*   **T1190:** Exploit Public Facing Application
*   **T1078:** Valid Accounts
*   **T1021.001:** Remote Desktop Protocol
*   **T1003.001:** LSASS Memory Dumping
*   **T1036.005:** Masquerading
*   **T1558.001:** Golden Ticket

## 🚨 Blue Team Takeaways

If I was defending this network, here is what I would recommend to stop this attack:

1. **Patch & Clean Up:** Patch public web servers and remove vulnerable apps like DVWA.
2. **Monitor Command Lines:** Set up alerts for certutil and PowerShell downloading files from the internet to catch Mimikatz early.
3. **Lock Down Memory:** Turn on Windows Defender Credential Guard to stop attackers from dumping memory.
4. **Watch Kerberos:** Monitor Kerberos logs for abnormal ticket lifespans to catch Golden Tickets.

## 📄 Full Investigation Report

You can view my full step by step PDF report with all the Splunk and Wireshark screenshots right here:

👉 **[Click here to view the full PDF writeup](https://github.com/danielabc123/BTLO-DomainNance-Incident-Response-Lab-WriteUp-/blob/main/DomainNance%20Write%20Up..pdf)**

***
**Author:** Daniel Badawi
