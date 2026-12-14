---
tags: [tool, cybersec, web-appsec]
aliases: [ZAP, OWASP Zed Attack Proxy]
ports_protocols: [HTTP/80, HTTPS/443]
privileges: "user"
opsec_noise: "Medio (passivo in intercettazione, rumoroso in scanning attivo)"
date: 2026-12-13
---

# 🛠️ owasp-zap

## 📖 Descrizione e Funzionamento

**OWASP Zed Attack Proxy (ZAP)** è un proxy di intercettazione open-source per la sicurezza delle applicazioni web e delle API. Come altri proxy intercettori, si interpone tra il client e l'applicazione bersaglio per catturare e analizzare le richieste e le risposte HTTP/HTTPS.

Viene utilizzato per estrarre esempi di richieste reali, comprendere il contesto applicativo e analizzare i flussi di dati durante le attività di valutazione della sicurezza web. Integra funzionalità di proxy, **fuzzing** e scansione automatizzata (es. rilevamento di **HTTP Parameter Pollution - HPP** e librerie JavaScript obsolete) ed è disponibile su [github.com/zaproxy/zaproxy](https://github.com/zaproxy/zaproxy).

## 💻 Sintassi Base / Avvio

```bash
N/D negli appunti
```

## 🚩 Opzioni, Flag e Moduli Principali

- `N/D negli appunti`

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Intercettazione e analisi dei flussi applicativi

- **Obiettivo:** Estrarre esempi di richieste reali per mappare il comportamento dell'applicazione e delle API.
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

- **Privilegi e Requisiti:** Richiede la configurazione del proxy lato client e la fiducia nel certificato root di ZAP per l'ispezione TLS/HTTPS.
- **Limiti e Falsi Positivi:** L'esecuzione di test attivi su sistemi in produzione è subordinata ai vincoli definiti nelle *Rules of Engagement* (es. divieto di test invasivi su database critici).

## 🛡️ Rilevamento e Difesa (Blue Team)

- Analizzare i log applicativi e gli alert WAF per rilevare scansioni automatizzate o manipolazioni dei parametri delle richieste.
- Applicare validazione lato server, autenticazione robusta e rate limiting sulle API esposte.

## 🔗 Argomenti Correlati

- **Teoria:** [[analisi-api-e-documentazione-tecnica]] · [[framework-e-standard-metodologici]] · [[protocollo-http-e-gestione-sessioni]]
- **Tool correlati:** [[burp-suite]]
- **Playbook:** N/D
