# Threat Coverage Digest: New Malware Reports and 5K+ Detection Rules

November was a packed month for detection coverage. We rolled out new behavioral insights, broadened our visibility across multiple threat families, and strengthened rulesets at every layer. On top of that, our analysts uncovered and documented a new phishing wave targeting Italian organizations through malicious PDF attachments, now fully mapped in a dedicated TI report.

Let’s walk through the full set of improvements we delivered this month.

## Threat Intelligence Reports

In November, we published several [new TI Reports](https://intelligence.any.run/reports/11-25-italian-target-phishing?utm_source=github&utm_medium=article&utm_campaign=digest_nov_25&utm_content=linktoti&utm_term=101225) covering threats that are currently targeting companies around the world. The four of them are open to everyone:

- [RoningLoader, HoldingHands, Snowlight](https://intelligence.any.run/reports/69280f8e6d50f714f87222a3?utm_source=github&utm_medium=article&utm_campaign=digest_nov_25&utm_content=linktoti&utm_term=101225): APT-Q-27 loader chain, stealthy RAT, and Linux VShell dropper enabling cross-platform compromise of enterprise and server environments.
- [PDFChampions, Efimer, BTMOB](https://intelligence.any.run/reports/11-20-threat-brief-pdfchampions-efimer-btmob?utm_source=github&utm_medium=article&utm_campaign=digest_nov_25&utm_content=linktoti&utm_term=101225): Malvertising-based browser hijacker, Tor-hosted cryptocurrency stealer, and Android MaaS trojan abusing Accessibility to drain banking, fintech, and wallet applications.
- [Monkey, Phoenix, NonEuclid](https://intelligence.any.run/reports/11-14-threat-brief-monkey-phoenix-noneuclid?utm_source=github&utm_medium=article&utm_campaign=digest_nov_25&utm_content=linktoti&utm_term=101225): AI-generated Linux ransomware, espionage-focused backdoor, and dual-use RAT–ransomware illustrating convergence of state-aligned techniques and financially motivated crimeware.
- [Valkyrie, Sfuzuan, Sorvepotel](https://intelligence.any.run/reports/11-05-threat-brief-valkyrie-sfuzuan-sorvepotel?utm_source=github&utm_medium=article&utm_campaign=digest_nov_25&utm_content=linktoti&utm_term=101225): Windows stealer MaaS, adaptable backdoor, and WhatsApp-propagating campaign weaponizing social trust and messaging channels for large-scale infection.

We also wrote an [extensive report](https://intelligence.any.run/reports/11-25-italian-target-phishing?utm_source=github&utm_medium=article&utm_campaign=digest_nov_25&utm_content=linktoti&utm_term=101225) exclusively for the [TI Lookup Premium](https://intelligence.any.run/plans/?utm_source=github&utm_medium=article&utm_campaign=Threat_Coverage_Digest_November_2025&utm_term=101225&utm_content=linktotiplans) subscribers. It goes in-depth on a phishing campaign aimed specifically at Italian organizations across transportation, tourism, telecom, IT, and government sectors. The activity relies on PDF attachments disguised as official documents, each redirecting victims to counterfeit Microsoft login pages built to harvest corporate credentials.

![image](https://github.com/user-attachments/assets/165ccf45-92c3-4374-9e97-7eb711bfca84)

The report outlines:

- A consistent lure pattern using Italian-language prompts inviting recipients to “review” or “sign” a document
- PDF filenames following a shared template: `Allegato_Ufficiale_<variable>.pdf`
- Brand impersonation, including well-known Italian companies, to raise credibility
- Redirect chains leveraging both compromised domains and attacker-controlled infrastructure (e.g., `phebeschool.org`, `mircosotfonilne.ru`, `vorn.revolucionww.com`)
- Browser fingerprinting behavior tied to data collection on victim systems
- Email templates localized in Italian, with urgent subject lines pushing immediate action

We also included ready-to-use [TI Lookup queries](https://any.run/threat-intelligence-lookup/?utm_source=github&utm_medium=article&utm_campaign=Threat_Coverage_Digest_November_2025&utm_content=linktotilookuplanding) so analysts can surface related samples quickly, track the filename cluster, and follow the network infrastructure across recent public analysis sessions.

## Behavior Signatures

In November, we expanded the malicious behavior coverage of [ANY.RUN’s Interactive Sandbox](https://any.run/features/?utm_source=github&utm_medium=article&utm_campaign=Threat_Coverage_Digest_November_2025&utm_term=101225&utm_content=linktosandboxlanding) with 52 new signatures across ransomware families, loaders, post-exploitation tools, and suspicious PowerShell activity. These additions help analysts surface malicious behavior earlier, reduce repeated checks, and speed up root-cause discovery.

Here are the latest signatures added:

- [JSGuldr](https://app.any.run/tasks/44524172-990d-4cc0-9b89-b18b607b5bff?utm_source=github&utm_medium=article&utm_campaign=Threat_Coverage_Digest_November_2025&utm_term=101225&utm_content=linktoservice)
![image](https://github.com/user-attachments/assets/27bc40e4-76c1-49a2-a153-c0eb3099faf9)
 
- [LockerGoga](https://app.any.run/tasks/45fe2e01-fc4e-4a2d-b9ca-718da7cf777e?utm_source=github&utm_medium=article&utm_campaign=Threat_Coverage_Digest_November_2025&utm_term=101225&utm_content=linktoservice)
- [UDPGangster](https://app.any.run/tasks/49525905-851a-4609-b0bb-f92395b9dc39?utm_source=github&utm_medium=article&utm_campaign=Threat_Coverage_Digest_November_2025&utm_term=101225&utm_content=linktoservice)
- [WastedLocker](https://app.any.run/tasks/aa328ef5-d4a7-459c-b5aa-534dc62653ed?utm_source=github&utm_medium=article&utm_campaign=Threat_Coverage_Digest_November_2025&utm_term=101225&utm_content=linktoservice)
- [RoningLoader](https://app.any.run/tasks/03290208-8aa2-46e5-8e65-9aaa07abb820?utm_source=github&utm_medium=article&utm_campaign=Threat_Coverage_Digest_November_2025&utm_term=101225&utm_content=linktoservice)
- [PureHVNC mutex](https://app.any.run/tasks/0e9c1647-faf5-429d-a440-2f9c0d33c4f5?utm_source=github&utm_medium=article&utm_campaign=Threat_Coverage_Digest_November_2025&utm_term=101225&utm_content=linktoservice)
- [AURA](https://app.any.run/tasks/765177d4-ade9-4ed1-aa51-8cfa6e23313e?utm_source=github&utm_medium=article&utm_campaign=Threat_Coverage_Digest_November_2025&utm_term=101225&utm_content=linktoservice)
- [Possible Kerberos ticket injection (PowerShell)](https://app.any.run/tasks/09c113a4-666f-4f40-b6d9-65b8d4f4896a?utm_source=github&utm_medium=article&utm_campaign=Threat_Coverage_Digest_November_2025&utm_term=101225&utm_content=linktoservice)
  ![image](https://github.com/user-attachments/assets/54d68c3a-4221-426f-ba85-29518bba75b8)
- [CVE-2025-6218](https://app.any.run/tasks/aa8cb54c-c3b3-49ec-ad51-24b8cdb26963?utm_source=github&utm_medium=article&utm_campaign=Threat_Coverage_Digest_November_2025&utm_term=101225&utm_content=linktoservice)
- [Compromised SteamCleaner](https://app.any.run/tasks/dcaeb1bc-4e4e-416d-abd5-89dc87cc9f6d?utm_source=github&utm_medium=article&utm_campaign=Threat_Coverage_Digest_November_2025&utm_term=101225&utm_content=linktoservice)
- [LockerGoga](https://app.any.run/tasks/fe4a9705-28a4-49d1-a08e-99633d29d83b?utm_source=github&utm_medium=article&utm_campaign=Threat_Coverage_Digest_November_2025&utm_term=101225&utm_content=linktoservice)
- [UDPGangster](https://app.any.run/tasks/76153011-c00e-4fa9-a660-dd6514b8634f?utm_source=github&utm_medium=article&utm_campaign=Threat_Coverage_Digest_November_2025&utm_term=101225&utm_content=linktoservice)
- [PowerShell memory allocation]()
- [Possible path obfuscation (PowerShell)](https://app.any.run/tasks/c54a2972-578b-4768-958b-0104f994c27a/?utm_source=github&utm_medium=article&utm_campaign=Threat_Coverage_Digest_November_2025&utm_term=101225&utm_content=linktoservice)
- [NetworkMiner](https://app.any.run/tasks/14ae98e0-1490-4e47-8ba2-89c7cff664d3/?utm_source=github&utm_medium=article&utm_campaign=Threat_Coverage_Digest_November_2025&utm_term=101225&utm_content=linktoservice)
- [Intercepter-NG](https://app.any.run/tasks/8a62687c-2222-4680-ba21-70367a7ffc51/?utm_source=github&utm_medium=article&utm_campaign=Threat_Coverage_Digest_November_2025&utm_term=101225&utm_content=linktoservice)
- [Snowlight](https://app.any.run/tasks/1f1ae98d-466d-4192-9bca-12c80382d373?utm_source=github&utm_medium=article&utm_campaign=Threat_Coverage_Digest_November_2025&utm_term=101225&utm_content=linktoservice)
- [RawCap](https://app.any.run/tasks/b45bed10-a51a-4dbf-a65d-8d1bec8cfba4?utm_source=github&utm_medium=article&utm_campaign=Threat_Coverage_Digest_November_2025&utm_term=101225&utm_content=linktoservice)
- [PDFChampions mutex](https://app.any.run/tasks/a5773201-8044-4246-82f8-20d0c162a02d?utm_source=github&utm_medium=article&utm_campaign=Threat_Coverage_Digest_November_2025&utm_term=101225&utm_content=linktoservice)

## YARA Rules

We added 9 YARA rules in November to improve early detection of ransomware, RAT families, and network-proxy tooling. These rules help analysts flag suspicious samples even before execution, making triage faster and more reliable.

- [Pulsar](https://app.any.run/tasks/021ec2a5-1661-4f30-8a30-54e4bd0d3fba?utm_source=github&utm_medium=article&utm_campaign=Threat_Coverage_Digest_November_2025&utm_term=101225&utm_content=linktoservice)
- [Noneuclid](https://app.any.run/tasks/6b7b6d70-b0f1-487a-90d5-a1b08952b4f1?utm_source=github&utm_medium=article&utm_campaign=Threat_Coverage_Digest_November_2025&utm_term=101225&utm_content=linktoservice)
- [GhostSocks](https://app.any.run/tasks/07e76c41-33f7-44a4-bf8c-8f636010d46a?utm_source=github&utm_medium=article&utm_campaign=Threat_Coverage_Digest_November_2025&utm_term=101225&utm_content=linktoservice)
- [Qilin](https://app.any.run/tasks/a23d242c-da9f-4444-961f-3ce74ac7dcd2?utm_source=github&utm_medium=article&utm_campaign=Threat_Coverage_Digest_November_2025&utm_term=101225&utm_content=linktoservice)

## Suricata Rules

In November, we added 2,184 new Suricata rules, strengthening network-level detection for RAT traffic, stealer activity, and modern phishing techniques. These additions expand coverage for TLS fingerprinting and browser-based deception tactics.

![image](https://github.com/user-attachments/assets/6fd94c0a-aeec-47c1-9913-98957a52cbba)


- [GravityRAT JA3](https://app.any.run/tasks/2047f3e6-73db-4771-bd43-a7aaeffbfa2a?utm_source=github&utm_medium=article&utm_campaign=Threat_Coverage_Digest_November_2025&utm_term=101225&utm_content=linktoservice) (`sid:84000202`): Identifies GravityRAT network activity by previously unlisted JA3 TLS fingerprint.
- [SalatStealer JA3](https://app.any.run/tasks/d3af3496-9de1-4369-93e7-cd069939090d?utm_source=github&utm_medium=article&utm_campaign=Threat_Coverage_Digest_November_2025&utm_term=101225&utm_content=linktoservice) (`sid:84000205`): Identifies SalatStealer network activity by previously unlisted JA3 TLS fingerprint.
- [Browser-in-the-Browser phishing attack](https://app.any.run/tasks/d112877b-b6bc-4a8e-b04c-50e2a96cf301?utm_source=github&utm_medium=article&utm_campaign=Threat_Coverage_Digest_November_2025&utm_term=101225&utm_content=linktoservice) (`sid:85005418`): Detects a phishing technique that simulates new browser window with legitimate domain within the actual browser window.
