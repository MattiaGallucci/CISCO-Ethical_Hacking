---
tags: [tool, cybersec, exploitation, post-exploitation]
aliases: []
ports_protocols: [HTTPS/443]
privileges: "user (richiede chiave API AWS compromessa)"
opsec_noise: "Rumoroso (interroga API AWS, registrato in CloudTrail se attivo)"
date: 2026-12-14
---

# 🛠️ pacu

## 📖 Descrizione e Funzionamento

**Pacu** ([github.com/RhinoSecurityLabs/pacu](https://github.com/RhinoSecurityLabs/pacu)), sviluppato da Rhino Security Labs, è un framework open-source modulare (simile a Metasploit) interamente focalizzato sul penetration testing e sull'**exploitation di ambienti AWS**. Automatizza enumerazione dei privilegi, escalation IAM, bypass dei log **CloudTrail**, movimento laterale ed esfiltrazione dati a partire da una chiave API compromessa.

## 💻 Sintassi Base / Avvio

```bash
N/D negli appunti
```

## 🚩 Opzioni, Flag e Moduli Principali

- `N/D negli appunti`

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Post-exploitation ed escalation IAM su AWS

- **Obiettivo:** Enumerare i permessi di una chiave API AWS compromessa e scalare i privilegi.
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

- **Privilegi e Requisiti:** Richiede chiavi API AWS (`AccessKeyID` / `SecretAccessKey`).
- **Limiti e Falsi Positivi:** Le chiamate API sono tracciate da AWS CloudTrail.

## 🛡️ Rilevamento e Difesa (Blue Team)

- Proteggere CloudTrail da disabilitazioni, applicare il minimo privilegio IAM e monitorare chiamate API anomale (es. GuardDuty).

## 🔗 Argomenti Correlati

- **Teoria:** [[sicurezza-del-cloud-computing]]
- **Tool correlati:** [[nimbostratus]] · [[scoutsuite]] · [[cloud-custodian]]
- **Playbook:** N/D
