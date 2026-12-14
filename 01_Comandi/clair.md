---
tags: [tool, cybersec, sistema-rete]
aliases: []
ports_protocols: []
privileges: "user"
opsec_noise: "Passivo (analisi statica dei layer dei container)"
date: 2026-12-14
---

# 🛠️ clair

## 📖 Descrizione e Funzionamento

**Clair** ([github.com/quay/clair](https://github.com/quay/clair)) è un framework open-source per l'analisi statica delle vulnerabilità all'interno dei layer dei container (immagini **Docker** e **appc**).

## 💻 Sintassi Base / Avvio

```bash
N/D negli appunti
```

## 🚩 Opzioni, Flag e Moduli Principali

- `N/D negli appunti`

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Analisi statica dei layer di un'immagine container

- **Obiettivo:** Rilevare vulnerabilità note nei singoli layer delle immagini prima del rilascio.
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
- **Limiti e Falsi Positivi:** Analisi puramente statica; non rileva anomalie a runtime.

## 🛡️ Rilevamento e Difesa (Blue Team)

- Abbinare Clair a strumenti di monitoraggio runtime come `[[falco]]`.

## 🔗 Argomenti Correlati

- **Teoria:** [[sicurezza-virtualizzazione-container-e-kubernetes]]
- **Tool correlati:** [[grype]] · [[dagda]] · [[falco]]
- **Playbook:** N/D
