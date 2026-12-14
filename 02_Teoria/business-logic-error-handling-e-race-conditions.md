---
tags: [theory, cybersec, web-appsec]
aliases: [Business Logic Flaws, CWE-840, CWE-798, Race Condition, TOCTOU, SRI, Improper Error Handling]
standards: [CWE-840, CWE-798, OWASP]
ports_protocols: [HTTP/80, HTTPS/443]
date: 2026-12-13
---

# 🧠 Business Logic Flaws, Error Handling, Race Condition e Code Signing

## 📖 Definizione e Principio di Funzionamento

Raccolta di vulnerabilità logiche, implementative e architetturali che non dipendono da semplici errori sintattici di injection, ma da difetti di progettazione, gestione degli errori o temporizzazione.

## ⚔️ Vettori di Attacco e Varianti

1. **Falle nella Logica di Business (CWE-840):** Abuso dei flussi operativi legittimi (es. quantità negative nel carrello, riutilizzo di codici sconto monouso, bypass autenticazione/autorizzazione per flusso errato). **Non rilevabili da scanner automatizzati (DAST)** perché privi di comprensione semantica.
2. **Commenti nel Codice Sorgente & Credenziali Hardcoded (CWE-798):** Esposizione di password, chiavi API o dettagli architetturali nei commenti o cablati nel sorgente.
3. **Gestione Impropria degli Errori (*Improper Error Handling*):** Stack trace, dump DB ed eccezioni dettagliate esposte al client.
4. **Race Condition / TOCTOU (*Time of Check to Time of Use*):** Sfruttamento della finestra temporale tra la verifica di un controllo di sicurezza e l'esecuzione dell'azione (es. durante il ricaricamento delle ACL su un firewall/IPS).

## 🛡️ Hardening, Mitigazione e Rilevamento

- **Business Logic:** Validazione rigorosa lato server su ogni passaggio del flusso e *Threat Modeling* in progettazione.
- **Error Handling:** Framework centralizzato che mostri solo messaggi generici all'utente e salvi i dettagli nei log protetti.
- **Integrità del Codice:** **Firma del codice (PKI)** tramite chiave privata dello sviluppatore e **Subresource Integrity (SRI)** (verifica tramite hash crittografico) per librerie di terze parti/CDN.

## 🔗 Collegamenti

- **Strumenti e Comandi:** [[burp-suite]] · [[owasp-zap]]
- **Concetti correlati:** [[analisi-api-e-documentazione-tecnica]] · [[sql-injection]]
- **Playbook:** N/D
