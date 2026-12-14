---
tags: [tool, cybersec, web-appsec, ricognizione-osint]
aliases: []
ports_protocols: [HTTP/80, HTTPS/443]
privileges: "user"
opsec_noise: "Rumoroso (brute-force ad alta velocità di directory e file)"
date: 2026-12-13
---

# 🛠️ gobuster

## 📖 Descrizione e Funzionamento

**gobuster** ([github.com/OJ/gobuster](https://github.com/OJ/gobuster)) è uno strumento di enumerazione rapida scritto in Go, utilizzato nella ricognizione attiva per eseguire il brute-forcing di directory e file nascosti su applicazioni web tramite wordlist mirate.

## 💻 Sintassi Base / Avvio

```bash
N/D negli appunti
```

## 🚩 Opzioni, Flag e Moduli Principali

- `N/D negli appunti`

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Enumerazione di directory web tramite wordlist

- **Obiettivo:** Mappare percorsi, file e pannelli nascosti su un server web target.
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

- **Privilegi e Requisiti:** Utente standard; richiede una wordlist adeguata.
- **Limiti e Falsi Positivi:** Genera un elevato volume di richieste 404 facilmente rilevabile da IDS/WAF.

## 🛡️ Rilevamento e Difesa (Blue Team)

- Configurare rate limiting e WAF per bloccare picchi di richieste 404; rimuovere file e directory non necessari dal web root.

## 🔗 Argomenti Correlati

- **Teoria:** [[enumerazione-e-scansione-porte]] · [[analisi-api-e-documentazione-tecnica]]
- **Tool correlati:** [[ffuf]] · [[feroxbuster]] · [[nikto]]
- **Playbook:** N/D
