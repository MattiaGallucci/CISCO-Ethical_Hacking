---
tags: [tool, cybersec, ricognizione-osint]
aliases: []
ports_protocols: [HTTPS/443]
privileges: "user"
opsec_noise: "Medio (enumerazione tramite dizionari su endpoint cloud pubblici)"
date: 2026-12-14
---

# 🛠️ cloudbrute

## 📖 Descrizione e Funzionamento

**CloudBrute** ([github.com/0xsha/CloudBrute](https://github.com/0xsha/CloudBrute)) è uno strumento per l'enumerazione di infrastrutture e l'individuazione di asset cloud dimenticati o esposti (bucket S3, Azure Blobs, app web, funzioni serverless, VM, container) su **AWS**, **Azure**, **GCP** e **DigitalOcean** tramite wordlist.

## 💻 Sintassi Base / Avvio

```bash
N/D negli appunti
```

## 🚩 Opzioni, Flag e Moduli Principali

- `N/D negli appunti`

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Ricerca di bucket e risorse cloud esposte

- **Obiettivo:** Individuare storage bucket o app cloud associati a un'organizzazione.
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

- **Privilegi e Requisiti:** Utente standard.
- **Limiti e Falsi Positivi:** N/D

## 🛡️ Rilevamento e Difesa (Blue Team)

- Bloccare l'accesso pubblico ai bucket S3/Blob e adottare nomi non predicibili.

## 🔗 Argomenti Correlati

- **Teoria:** [[sicurezza-del-cloud-computing]]
- **Tool correlati:** [[scoutsuite]] · [[pacu]]
- **Playbook:** N/D
