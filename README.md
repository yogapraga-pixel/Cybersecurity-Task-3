🛡️ Task 3 – Nessus Vulnerability Assessment
📌 Objective

Perform a vulnerability assessment on your own system using Tenable Nessus Essentials, identify security issues, and review detailed findings for selected vulnerabilities.

🚀 Steps Performed
1️⃣ Installed Nessus Essentials

Downloaded Nessus Essentials from: https://www.tenable.com/products/nessus/nessus-essentials

Installed and activated with a free activation code.

2️⃣ Initial Setup

Accessed Nessus at:

https://localhost:8834


Selected Register for Nessus Essentials

Allowed Nessus to initialize and compile plugins.

3️⃣ Created a New Scan

Chose Basic Network Scan template.

Named the scan: My PC Vulnerability Scan

Added my own IP address (from ipconfig):

192.168.56.1


Saved and launched the scan.

4️⃣ Scan Execution

Nessus scanned the host for open ports, services, and vulnerabilities.

Waited for the scan to finish (status changed from Running → Completed).

📊 Results Summary
Host Scanned: 192.168.56.1
Total Vulnerabilities Found: 52

Severity breakdown:

🟠 Medium: 1

🔵 Low / Info: Remaining findings

Top Finding (Example):
🔸 SMB Signing Not Required (Medium Severity)

Description:
Remote attackers may perform man-in-the-middle attacks because SMB signing is not enforced.

Solution:
Enable "Digitally sign communications (always)" in Windows SMB configuration.

📝 Conclusion

The Nessus vulnerability scan successfully identified multiple issues on my system. The results demonstrate how misconfigurations and exposed services can increase security risk. The findings provide actionable guidance to improve my system’s security posture.

This task improved my hands-on understanding of:

Vulnerability scanning

Host discovery

Reading and interpreting security findings

Understanding severity (CVSS)

Applying recommended security fixes