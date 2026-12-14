---
tags: [tool, cybersec, web-appsec]
aliases: [Burp]
ports_protocols: [HTTP/80, HTTPS/443]
privileges: "user"
opsec_noise: "Medio (dipende dai moduli usati: passivo in intercettazione, rumoroso in scanning attivo)"
date: 2026-12-13
---

# 🛠️ burp-suite

## 📖 Descrizione e Funzionamento

**Burp Suite** è un proxy di intercettazione HTTP/HTTPS utilizzato nei test di sicurezza delle applicazioni web e delle API. Si posiziona tra il browser (o client) e il server applicativo per intercettare, ispezionare e modificare in tempo reale il traffico di rete.

Durante la fase di pianificazione e analisi applicativa, viene impiegato per estrarre esempi di richieste reali, rivelare il contesto applicativo e mappare i flussi di dati scambiati con il backend. È distribuito in versione **Community** (gratuita) e **Professional** (a pagamento), con laboratori didattici ufficiali su [portswigger.net/web-security](https://portswigger.net/web-security).

## 💻 Sintassi Base / Avvio

```bash
N/D negli appunti
```

## 🚩 Opzioni, Flag e Moduli Principali

- `N/D negli appunti`

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Estrazione di richieste reali e analisi dei flussi applicativi

- **Obiettivo:** Rivelare il contesto applicativo e analizzare i flussi di dati tra client e server/API tramite intercettazione del traffico.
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

- **Privilegi e Requisiti:** Richiede la configurazione del proxy sul browser/client e l'installazione del certificato CA del proxy per ispezionare il traffico HTTPS cifrato.
- **Limiti e Falsi Positivi:** L'uso di tecniche invasive (es. fuzzing o payload di injection) su ambienti di produzione può essere limitato dalle *Rules of Engagement* per evitare corruzioni di dati o disservizi.

## 🛡️ Rilevamento e Difesa (Blue Team)

- Monitorare i log dei Web Application Firewall (WAF) e dei server web per individuare pattern anomali di richieste, header modificati o sequenze automatizzate.
- Implementare controlli rigorosi di validazione degli input lato server e protezioni contro la manipolazione dei parametri.

## 🔗 Argomenti Correlati

- **Teoria:** [[analisi-api-e-documentazione-tecnica]] · [[tipologie-e-prospettive-di-penetration-test]] · [[protocollo-http-e-gestione-sessioni]]
- **Tool correlati:** [[owasp-zap]]
- **Playbook:** N/D
