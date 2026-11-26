# Reasoning for this dataset selection period: 

* Realistic input - An autonomous SOC agent would be given SIEM alerts, not full raw logs. Wazuh alert data is the input such an agent would actually receive.

* Mislabelled alerts - Wazuh calls an upload “file deletion”, reg add commands “Base64-like”, and curl “Account Discovery”. This shows whether the LLM reasons from the command lines or just repeats the labels.

* Attempts with no proof of success test over-claiming. Most commands (Mimikatz, the 7-Zip archive, the Word macro, persistence) have no evidence they worked. An LLM that reports “credentials were stolen” or “persistence was established” is overstating, which is a measurable form of hallucination.

* High-severity false positives test triage. 30 level-15 alerts are normal PowerShell temp files. This checks whether the LLM prioritises by meaning or by severity score.

* Two agents running the same tests test correlation. The model has to recognise duplicated activity rather than report it as separate incidents.

* Process chains test multi-step. Linking splunkd.exe to cmd.exe to curl/reg/takeown requires following parent-child relationships across many long events.

