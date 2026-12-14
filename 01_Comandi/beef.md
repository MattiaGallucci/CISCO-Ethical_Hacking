---
tags: [tool, cybersec, web-appsec, social-engineering]
aliases: [Browser Exploitation Framework]
ports_protocols: [HTTP/3000, HTTP/80, HTTPS/443]
privileges: "user | root/sudo"
opsec_noise: "Medio/Rumoroso (esegue moduli JS attivi nel browser della vittima)"
date: 2026-12-13
---

# 🛠️ beef

## 📖 Descrizione e Funzionamento

Il **Browser Exploitation Framework (BeEF)** ([beefproject.com](https://beefproject.com), [github.com/beefproject/beef](https://github.com/beefproject/beef)) è uno strumento professionale focalizzato sullo sfruttamento delle vulnerabilità lato client, che consente di manipolare il comportamento degli utenti attraverso il browser web.

Opera tipicamente sfruttando vulnerabilità **XSS (Cross-Site Scripting)** per "agganciare" (*hook*) il browser della vittima. Una volta stabilita la connessione, l'attaccante controlla il browser tramite una console web attiva di default sulla **porta 3000**.

## 💻 Sintassi Base / Avvio

```bash
N/D negli appunti (console web di controllo attiva sulla porta 3000)
```

## 🚩 Opzioni, Flag e Moduli Principali

- **Sottrazione di Cookie:** Estrazione dei cookie di sessione per furto d'identità o bypass dell'autenticazione.
- **Notifiche Fraudolente:** Generazione di falsi avvisi di sistema o aggiornamenti browser nella finestra della vittima per indurla a scaricare malware o rivelare credenziali.
- **Manipolazione degli Utenti / Escalation:** Orchestrazione di attacchi successivi all'hook del browser per scalare i privilegi o ottenere persistenza nella rete della vittima.

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Aggancio (Hook) del browser tramite XSS

- **Obiettivo:** Controllare da remoto il browser della vittima per eseguire moduli di ingegneria sociale o furto di sessione.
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

- **Privilegi e Requisiti:** Richiede che la vittima esegua lo script di hook (tipicamente tramite XSS o sito compromesso) e mantenga la scheda del browser aperta.
- **Limiti e Falsi Positivi:** La chiusura del browser interrompe l'hook, a meno che non siano state eseguite azioni di persistenza.

## 🛡️ Rilevamento e Difesa (Blue Team)

- Mitigare le vulnerabilità XSS tramite sanitizzazione degli input, *Content Security Policy (CSP)* rigorose e flag `HttpOnly` sui cookie di sessione.
- Utilizzare browser isolati/virtuali e monitorare connessioni anomale verso porte non standard (es. porta `3000`).

## 🔗 Argomenti Correlati

- **Teoria:** [[tecniche-di-ingegneria-sociale]]
- **Tool correlati:** [[setoolkit]] · [[burp-suite]] · [[owasp-zap]]
- **Playbook:** N/D
