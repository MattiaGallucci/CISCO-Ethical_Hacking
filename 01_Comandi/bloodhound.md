---
tags: [tool, cybersec, windows-ad, post-exploitation]
aliases: [Segugio]
ports_protocols: [LDAP/389, SMB/445]
privileges: "user"
opsec_noise: "Medio (query LDAP/AD per mappatura relazioni)"
date: 2026-12-14
---

# 🛠️ bloodhound

## 📖 Descrizione e Funzionamento

**BloodHound** ([github.com/BloodHoundAD/Bloodhound](https://github.com/BloodHoundAD/Bloodhound)) è un'applicazione web a pagina singola basata su JavaScript che sfrutta la **teoria dei grafi** per mappare e rivelare relazioni complesse e percorsi di attacco (*attack paths*) nascosti all'interno di **Active Directory** e **Microsoft Azure**. È utilizzato sia dai Red Team per scalare i privilegi fino al Domain Controller, sia dai difensori per individuare ed eliminare tali percorsi.

## 💻 Sintassi Base / Avvio

```bash
N/D negli appunti
```

## 🚩 Opzioni, Flag e Moduli Principali

- `N/D negli appunti`

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Identificazione di Attack Paths in Active Directory / Azure

- **Obiettivo:** Visualizzare graficamente i percorsi di escalation verso Domain Admin.
- **Comando:**
  ```bash
  N/D negli appunti
  ```
- **Output di esempio e lettura:**
  ```text
  N/D negli appunti
  ```
  > **Analisi:** N/D negli appunti

## ⚠️ Note Operative, Limiti e Falsi Positivi

- **Privilegi e Requisiti:** Eseguibile con un account di dominio standard per la raccolta dati.
- **Limiti e Falsi Positivi:** N/D

## 🛡️ Rilevamento e Difesa (Blue Team)

- Utilizzare BloodHound in ottica difensiva per audit periodici dei permessi AD e monitorare enumerazioni LDAP massive.

## 🔗 Argomenti Correlati

- **Teoria:** [[attacchi-active-directory-e-kerberos]] · [[infrastrutture-c2-e-living-off-the-land]]
- **Tool correlati:** [[powersploit]] · [[powershell]]
- **Playbook:** N/D
