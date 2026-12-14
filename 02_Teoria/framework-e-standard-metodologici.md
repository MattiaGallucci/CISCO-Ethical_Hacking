---
tags: [theory, cybersec, governance-compliance]
aliases: [MITRE ATT&CK, OWASP WSTG, NIST SP 800-115, OSSTMM, PTES, ISSAF]
standards: [MITRE ATT&CK, OWASP WSTG, NIST SP 800-115, OSSTMM, PTES, ISSAF]
ports_protocols: []
date: 2026-12-13
---

# 🧠 Framework e Standard Metodologici

## 📖 Definizione e Principio di Funzionamento

I **framework e gli standard metodologici** forniscono processi strutturati, ripetibili e documentabili per guidare i professionisti della sicurezza durante un penetration test. L'adozione di tali standard assicura che l'attività sia allineata alle migliori pratiche del settore e che i risultati siano oggettivi e difendibili.

## ⚙️ Anatomia Tecnica e Meccanismo

Ogni framework copre aspetti complementari del ciclo di vita della valutazione di sicurezza:

- **MITRE ATT&CK** ([attack.mitre.org](https://attack.mitre.org)): Base di conoscenza sulle Tattiche, Tecniche e Procedure (TTP) degli avversari, organizzata in matrici che coprono l'intero ciclo di vita dell'attacco. Fornisce un linguaggio comune tra Red Team e Blue Team (risposta agli incidenti).
- **OWASP WSTG (Web Security Testing Guide)** ([owasp.org/www-project-web-security-testing-guide/](https://owasp.org/www-project-web-security-testing-guide/)): Guida completa per il testing delle applicazioni web, con vettori di attacco specifici (es. XSS, SQL injection, CSRF) e strategie di mitigazione.
- **NIST SP 800-115** ([csrc.nist.gov/publications/detail/sp/800-115/final](https://csrc.nist.gov/publications/detail/sp/800-115/final)): Pubblicazione ufficiale statunitense con linee guida per pianificazione e conduzione dei test di sicurezza informatica; riferimento industriale per la governance dei test.
- **OSSTMM (Open Source Security Testing Methodology Manual)** ([isecom.org](https://www.isecom.org)): Manuale focalizzato su test coerenti e misurabili tramite metriche operative e analisi della fiducia, coprendo sicurezza umana, fisica e wireless.
- **PTES (Penetration Testing Execution Standard)** ([pentest-standard.org](http://www.pentest-standard.org)): Definisce sette fasi cruciali di un incarico di penetration test, dalla ricognizione alla rendicontazione finale.
- **ISSAF (Information Systems Security Assessment Framework)**: Metodologia che struttura il processo in fasi sequenziali rigorose, tra cui mappatura della rete, escalation dei privilegi e mantenimento dell'accesso.

## ⚔️ Vettori di Attacco e Varianti

N/D negli appunti (standard di riferimento metodologico).

## 💥 Impatto e Exploit Chaining

- **Impatto diretto:** Standardizzazione delle procedure di audit, riduzione degli errori operativi e miglioramento della comunicazione tecnica tra team offensivi e difensivi.
- **Concatenamento:** N/D

## 🛡️ Hardening, Mitigazione e Rilevamento

- **Prevenzione / Hardening:** Adottare framework come **OWASP WSTG** durante il ciclo di sviluppo sicuro e **NIST SP 800-115** / **PTES** per governare i test periodici.
- **Rilevamento (Detection):** Mappare le regole di detection e i log di sicurezza sulle tecniche catalogate in **MITRE ATT&CK**.

## 🔗 Collegamenti

- **Strumenti e Comandi:** N/D
- **Concetti correlati:** [[hacking-etico-e-penetration-testing]] · [[attori-della-minaccia]] · [[tipologie-e-prospettive-di-penetration-test]]
- **Playbook:** N/D
