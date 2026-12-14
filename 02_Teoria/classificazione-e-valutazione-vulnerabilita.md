---
tags: [theory, cybersec, governance-compliance]
aliases: [CVE, CWE, CAPEC, CVSS, US-CERT, NIST CSF]
standards: [CVE, CWE, CAPEC, CVSS, NIST CSF]
ports_protocols: []
date: 2026-12-13
---

# 🧠 Classificazione e Valutazione delle Vulnerabilità

## 📖 Definizione e Principio di Funzionamento

La standardizzazione del linguaggio tecnico e delle metriche di rischio permette a team offensivi (Red Team), difensivi (Blue Team/PSIRT) e management di comunicare in modo univoco la gravità e la natura delle vulnerabilità.

## ⚙️ Anatomia Tecnica e Meccanismo

### Fonti Istituzionali di Ricerca
- **US-CERT** ([us-cert.gov](https://www.us-cert.gov)): Protezione dell'infrastruttura Internet nazionale USA e scambio informazioni.
- **Divisione CERT (Carnegie Mellon University)** ([cert.org](https://cert.org)): Coordinamento divulgazione vulnerabilità e formazione.
- **NIST** ([nist.gov/cyberframework](https://www.nist.gov/cyberframework)): Responsabile del **NIST Cybersecurity Framework (NIST CSF)**.
- **JPCERT** ([jpcert.or.jp/english/](https://www.jpcert.or.jp/english/)): Coordinamento CSIRT in Giappone e Asia-Pacifico.

### Standard di Classificazione
- **CAPEC** (*Common Attack Pattern Enumeration and Classification*): Dizionario MITRE degli schemi di attacco osservati nel mondo reale.
- **CVE** (*Common Vulnerabilities and Exposures* — [cve.mitre.org](https://cve.mitre.org)): Identificatori univoci nel formato `CVE-AAAA-NNNN` (es. `CVE-1999-0001`).
- **CWE** (*Common Weakness Enumeration* — [cwe.mitre.org](https://cwe.mitre.org)): Elenco sistematico delle debolezze software che costituiscono la causa radice delle vulnerabilità.

### Standard CVSS (*Common Vulnerability Scoring System*)
Gestito da **FIRST** ([first.org/cvss/](https://www.first.org/cvss/)), assegna un punteggio da **0 a 10** articolato in tre gruppi:
1. **Base Group (obbligatorio):** Caratteristiche intrinseche costanti nel tempo (sfruttabilità e impatto su Riservatezza **C**, Integrità **I**, Disponibilità **A**).
2. **Temporal Group:** Fattori variabili nel tempo (rilascio di exploit o patch ufficiali).
3. **Environmental Group:** Contesto specifico dell'organizzazione.
- **Scope Change (S):** Indica se la compromissione di un componente estende gli effetti negativi ad altri sistemi che non contengono il codice vulnerabile (es. un router compromesso che causa un DoS alla rete sottostante).

## ⚔️ Vettori di Attacco e Varianti

N/D negli appunti (standard di classificazione e scoring).

## 💥 Impatto e Exploit Chaining

- **Impatto diretto:** Supporta il triage e la prioritizzazione delle attività di remediation.
- **Concatenamento:** N/D

## 🛡️ Hardening, Mitigazione e Rilevamento

- **Prevenzione / Hardening:** Integrare i feed CVE e i punteggi CVSS (contestualizzati con *Environmental Group*) nel processo di Vulnerability Management.
- **Rilevamento (Detection):** Mappare gli schemi di attacco CAPEC sui sistemi di monitoraggio.

## 🔗 Collegamenti

- **Strumenti e Comandi:** N/D
- **Concetti correlati:** [[scansione-vulnerabilita-e-validazione]] · [[governance-del-rischio]]
- **Playbook:** N/D
