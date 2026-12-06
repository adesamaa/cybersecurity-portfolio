# MITRE ATT&CK Mapping - Investigation Log

## 1. Home Lab Attack Chain
![Home Lab ATT&CK Mapping](mitre-home-lab.svg)

| Technique | What I observed |
| --- | --- |
| T1046 | Network Service Discovery | Nmap scan found SSH (22) and HTTPS (443) open |
| T1110.001 Password Guessing | Hydra SSH brute force; Wazuh raised 2000+ alerts |

## 2. Phishing Investigations 
![Phishing ATT&CK Mapping](mitre-phishing.svg)

| Technique | What I observed | 
| --- | --- |
| T1566 Phishing | BTLO NDR-spoofing email; SOC282 typosquatted domain coffeeshooop.com | 

## 3. WordPress Compromise 
![WordPress ATT&CK Mapping](mitre-wordpress.svg)

| Technique | What I observed |
| --- | --- |
| T1190 Exploit Public-Facing Application | Contact Form 7 CVE-2020-35489 exploited |
| T1505.003 Web Shell | fr34k.php uploaded via Simple File List | 

## 4. WannaCry Memory Analysis 
![WannaCry ATT&CK Mapping](mitre-wannacry.svg)

| Technique | What I observed |
| --- | --- |
| T1204 User Execution | or4qtckT.exe executed from the Desktop |
| T1486 Data Encrypted for Impact | Files encrypted; 00000000.eky key file recovered |
| T1036 Masquerading | Random process name to avoid detection |

## 5. SOC335 Privilege Escalation 
![SOC335 ATT&CK Mapping](mitre-soc335.svg)

| Technique | What I observed |
| --- | --- |
| T1059.001 PowerShell | PowerShell was the parent of the malicious process |
| T1068 Exploitation for Privilege Escalation | CVE-2024-49138 exploitation detected | 
| T1036 Masquerading | svohost.exe mimicking svchost.exe from C:\temp |

