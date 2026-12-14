---
tags: [tool, cybersec, sistema-rete]
aliases: []
ports_protocols: []
privileges: "user"
opsec_noise: "Passivo (analisi locale di immagini container e filesystem)"
date: 2026-12-14
---

# 🛠️ grype

## 📖 Descrizione e Funzionamento

**Grype** ([github.com/anchore/grype](https://github.com/anchore/grype)), sviluppato da Anchore, è uno scanner di vulnerabilità open-source specifico per **immagini container (Docker)** e filesystem, in grado di mappare rapidamente le debolezze nei pacchetti software installati prima della distribuzione in produzione.

## 💻 Sintassi Base / Avvio

```bash
N/D negli appunti
```

## 🚩 Opzioni, Flag e Moduli Principali

- `N/D negli appunti`

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Scansione vulnerabilità di un'immagine Docker

- **Obiettivo:** Identificare pacchetti obsoleti e CVE note all'interno di un'immagine container.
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
- **Limiti e Falsi Positivi:** Come altri scanner statici, può segnalare falsi positivi in presenza di backporting delle patch.

## 🛡️ Rilevamento e Difesa (Blue Team)

- Integrare Grype nelle pipeline CI/CD per bloccare il deployment di immagini con vulnerabilità critiche.

## 🔗 Argomenti Correlati

- **Teoria:** [[sicurezza-virtualizzazione-container-e-kubernetes]]
- **Tool correlati:** [[clair]] · [[dagda]]
- **Playbook:** N/D
