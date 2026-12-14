---
tags: [tool, cybersec, sistema-rete]
aliases: []
ports_protocols: []
privileges: "user | root/sudo (per accesso al demone Docker)"
opsec_noise: "Passivo (analisi statica e scansione ClamAV su immagini/container)"
date: 2026-12-14
---

# 🛠️ dagda

## 📖 Descrizione e Funzionamento

**Dagda** ([github.com/eliasgranderubio/dagda](https://github.com/eliasgranderubio/dagda/)) è una suite di strumenti per l'analisi statica di immagini e container **Docker**, orientata a rilevare vulnerabilità, Trojan, backdoor e malware grazie all'integrazione nativa con il motore antivirus **ClamAV**.

## 💻 Sintassi Base / Avvio

```bash
N/D negli appunti
```

## 🚩 Opzioni, Flag e Moduli Principali

- `N/D negli appunti`

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Scansione malware e vulnerabilità su immagini Docker

- **Obiettivo:** Individuare backdoor o immagini compromesse (es. da attacchi alla supply chain su Docker Hub).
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

- **Privilegi e Requisiti:** Accesso al demone Docker e motore ClamAV aggiornato.
- **Limiti e Falsi Positivi:** N/D

## 🛡️ Rilevamento e Difesa (Blue Team)

- Scansionare tutte le immagini scaricate da registri pubblici prima dell'esecuzione.

## 🔗 Argomenti Correlati

- **Teoria:** [[sicurezza-virtualizzazione-container-e-kubernetes]]
- **Tool correlati:** [[grype]] · [[clair]]
- **Playbook:** N/D
