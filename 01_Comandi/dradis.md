---
tags: [tool, cybersec, governance-compliance]
aliases: [Dradis Framework, Dradis CE, Dradis PE]
ports_protocols: [HTTP/80, HTTPS/443]
privileges: "user"
opsec_noise: "Passivo (piattaforma locale/server di orchestrazione e reporting)"
date: 2026-12-14
---

# 🛠️ dradis

## 📖 Descrizione e Funzionamento

**Dradis Framework** è una piattaforma di orchestrazione e reporting utilizzata nei penetration test a lungo termine per centralizzare grandi volumi di log e risultati provenienti da scanner eterogenei. Importa i dati di molteplici tool e genera report standardizzati in formato **CSV**, **HTML** e **PDF**, supportando l'estendibilità tramite plugin personalizzati.

Esiste in due edizioni:
- **Dradis Community Edition (CE):** Versione open-source gratuita sotto licenza GPLv2 ([github.com/dradis/dradis-ce](https://github.com/dradis/dradis-ce)).
- **Dradis Professional Edition (PE):** Soluzione commerciale con moduli avanzati per project management aziendale e reportistica complessa ([dradisframework.com](https://dradisframework.com)).

## 💻 Sintassi Base / Avvio

```bash
N/D negli appunti
```

## 🚩 Opzioni, Flag e Moduli Principali

- `N/D negli appunti`

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Centralizzazione evidenze e generazione report

- **Obiettivo:** Aggregare output di più scanner, screenshot e note in un unico repository per generare il report finale (CSV/HTML/PDF).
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

- **Privilegi e Requisiti:** Utente standard; richiede validazione manuale dei dati importati dagli scanner per eliminare falsi positivi prima dell'esportazione.
- **Limiti e Falsi Positivi:** L'esportazione grezza dei risultati degli scanner senza analisi critica è una pratica scorretta.

## 🛡️ Rilevamento e Difesa (Blue Team)

- Proteggere l'istanza Dradis con autenticazione robusta e cifratura, poiché contiene evidenze altamente riservate delle vulnerabilità del cliente; sanificare i dati al termine dell'ingaggio.

## 🔗 Argomenti Correlati

- **Teoria:** [[reporting-e-comunicazione-pentest]]
- **Tool correlati:** [[nmap]] · [[burp-suite]] · [[owasp-zap]]
- **Playbook:** N/D
