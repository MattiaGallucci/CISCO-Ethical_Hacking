---
tags: [tool, cybersec, web-appsec, ricognizione-osint]
aliases: []
ports_protocols: [HTTP/80, HTTPS/443]
privileges: "user"
opsec_noise: "Rumoroso (scansione ricorsiva ad alte prestazioni)"
date: 2026-12-13
---

# 🛠️ feroxbuster

## 📖 Descrizione e Funzionamento

**feroxbuster** ([github.com/epi052/feroxbuster](https://github.com/epi052/feroxbuster)) è uno scanner ricorsivo ad alte prestazioni sviluppato in Rust per la ricerca di percorsi, directory e file nascosti nelle applicazioni web.

## 💻 Sintassi Base / Avvio

```bash
N/D negli appunti
```

## 🚩 Opzioni, Flag e Moduli Principali

- `N/D negli appunti`

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Scansione ricorsiva di directory web

- **Obiettivo:** Mappare ricorsivamente la struttura delle directory di un'applicazione web.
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

- **Privilegi e Requisiti:** Utente standard; richiede una wordlist.
- **Limiti e Falsi Positivi:** La scansione ricorsiva genera molte richieste e può attivare facilmente IDS/WAF.

## 🛡️ Rilevamento e Difesa (Blue Team)

- Applicare rate limiting, WAF e rimuovere risorse non pubbliche dal server web.

## 🔗 Argomenti Correlati

- **Teoria:** [[enumerazione-e-scansione-porte]] · [[analisi-api-e-documentazione-tecnica]]
- **Tool correlati:** [[gobuster]] · [[ffuf]]
- **Playbook:** N/D
