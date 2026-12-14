---
tags: [tool, cybersec, ricognizione-osint]
aliases: []
ports_protocols: [HTTP/80, HTTPS/443]
privileges: "user"
opsec_noise: "Passivo (scraping di documenti pubblici)"
date: 2026-12-14
---

# 🛠️ metagoofil

## 📖 Descrizione e Funzionamento

**metagoofil** ([github.com/laramies/metagoofil](https://github.com/laramies/metagoofil)) è uno strumento di ricognizione passiva progettato per eseguire lo scraping e l'estrazione sistematica dei metadati contenuti nei documenti pubblici (PDF, Microsoft Office, testo, immagini) di un'organizzazione, mappando nomi utente, versioni software, percorsi locali e modelli di stampanti.

## 💻 Sintassi Base / Avvio

```bash
N/D negli appunti
```

## 🚩 Opzioni, Flag e Moduli Principali

- `N/D negli appunti`

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Estrazione metadati da documenti pubblici

- **Obiettivo:** Raccogliere username, software e percorsi interni dai documenti pubblicati dal target.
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

- Sanitizzare i metadati di tutti i documenti PDF/Office prima della pubblicazione online.

## 🔗 Argomenti Correlati

- **Teoria:** [[ricognizione-attiva-e-passiva]]
- **Tool correlati:** [[exiftool]] · [[theharvester]]
- **Playbook:** [[ricognizione-passiva-osint-dominio]]
