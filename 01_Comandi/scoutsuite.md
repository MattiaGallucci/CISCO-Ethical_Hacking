---
tags: [tool, cybersec, governance-compliance]
aliases: []
ports_protocols: [HTTPS/443]
privileges: "user (richiede credenziali/ruolo di audit cloud)"
opsec_noise: "Passivo (interroga API di configurazione cloud)"
date: 2026-12-14
---

# 🛠️ scoutsuite

## 📖 Descrizione e Funzionamento

**ScoutSuite** ([github.com/nccgroup/ScoutSuite](https://github.com/nccgroup/ScoutSuite)), sviluppato da NCC Group, è un tool open-source di auditing multi-cloud (CSPM) per **AWS**, **Azure**, **GCP**, **OCI** e **Alibaba Cloud**. Interroga le API del provider per mappare le risorse ed evidenziare misconfigurazioni e violazioni delle best practice.

## 💻 Sintassi Base / Avvio

```bash
N/D negli appunti
```

## 🚩 Opzioni, Flag e Moduli Principali

- `N/D negli appunti`

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Audit di sicurezza multi-cloud

- **Obiettivo:** Valutare la postura di sicurezza e identificare misconfigurazioni su AWS/Azure/GCP.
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

- **Privilegi e Requisiti:** Richiede credenziali in sola lettura (*SecurityAudit*) sull'account cloud target.
- **Limiti e Falsi Positivi:** N/D

## 🛡️ Rilevamento e Difesa (Blue Team)

- Eseguire periodicamente ScoutSuite o `[[cloud-custodian]]` per individuare e correggere misconfigurazioni.

## 🔗 Argomenti Correlati

- **Teoria:** [[sicurezza-del-cloud-computing]]
- **Tool correlati:** [[cloudbrute]] · [[pacu]] · [[cloud-custodian]]
- **Playbook:** N/D
