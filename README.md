BTLO DomainNance Writeup: Active Directory Incident Response
This is my full incident response writeup for the BTLO DomainNance lab.

I investigated a simulated breach where an attacker gained initial access through a web server and escalated to full Domain Admin compromise. I used Wireshark to analyze the network traffic and Splunk to hunt through the Windows Event Logs.

The Attack Chain
Phase	What Happened	Tools Used
Initial Access	Attacker exploited a DVWA command injection vulnerability	Wireshark
Credential Access	Found hidden cleartext credentials in a file	Wireshark
Lateral Movement	Used RDP to log into an internal workstation	Splunk
Execution	Downloaded and ran Mimikatz to dump passwords	Splunk
Defense Evasion	Masked a malicious binary as svch0st.exe	Splunk
Domain Compromise	Forged a Golden Ticket using the KRBTGT hash	Splunk
MITRE ATT&CK Mapping
Here are the main techniques the attacker used during this breach:

Exploit Public Facing Application (T1190)

Valid Accounts (T1078)

Remote Desktop Protocol (T1021.001)

LSASS Memory Dumping (T1003.001)

Masquerading (T1036.005)

Golden Ticket (T1558.001)

Blue Team Takeaways
If I was defending this network, here is what I would recommend to stop this attack:

Patch public web servers and remove vulnerable apps like DVWA.

Set up alerts for certutil and PowerShell downloading files from the internet to catch Mimikatz early.

Turn on Windows Defender Credential Guard to stop attackers from dumping memory.

Monitor Kerberos logs for abnormal ticket lifespans to catch Golden Tickets.

Full Investigation Report
You can view my full step by step PDF report with all the Splunk and Wireshark screenshots right here:

Click here to view the full PDF writeup
[](https://github.com/user-attachments/files/36068646/DomainNance.Write.Up.1.pdf)

Author: Daniel Badawi
