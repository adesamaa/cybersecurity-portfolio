# Threat Intelligence: MITRE ATT&CK Mapping

ATT&CK Navigator layers mapping every technique I encountered across my hands-on investigations, one layer per incident.

| Investigation | Techniques | Layer |
| --- | --- | --- | 
| Home Lab Attack Chain | T1046, T1110.001 | [JSON](./mitre-home-lab.json) |
| Phishing Investigations | T1566 | [JSON](./mitre-phishing.json) |
| WordPress Compromise | T1190, T1505.003 | [JSON](./mitre-wordpress.json) |
| WannaCry Memory Analysis | T1204, T1486, T1036 | [JSON](./mitre-wannacry.json) |
| SOC335 Privilege Escalation | T1059.001, T1068, T1036 | [JSON](./mitre-soc335.json) |

Full mapping with evidence: [mitre-attack-mapping.md](./Mitre-attack-mapping.md)

** To explore a layer:** open
https://mitre-attack.github.io/attack-navigator/ , choose 
**Open Existing Layer**, then **Upload from local** and select a JSON file.

