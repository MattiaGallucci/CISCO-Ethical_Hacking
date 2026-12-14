---
tags: [theory, cybersec, web-appsec]
aliases: [CSRF, XSRF, Clickjacking, UI Redress Attack, Open Redirect]
standards: [OWASP]
ports_protocols: [HTTP/80, HTTPS/443]
date: 2026-12-13
---

# 🧠 CSRF, Clickjacking e Open Redirect

## 📖 Definizione e Principio di Funzionamento

Queste vulnerabilità sfruttano la fiducia del browser o dell'applicazione per indurre l'utente autenticato a compiere azioni involontarie o a visitare siti malevoli.

## ⚔️ Vettori di Attacco e Varianti

### Variante 1: Cross-Site Request Forgery (CSRF / XSRF)
* **Dinamica:** A differenza dell'XSS (che sfrutta la fiducia dell'utente nel sito), il CSRF sfrutta la **fiducia dell'applicazione nel browser dell'utente** (*session riding* / *one-click*). Se l'utente è autenticato, il browser allega automaticamente i cookie di sessione alla richiesta forzata (es. link `GET` per cambio password).

### Variante 2: Clickjacking (UI Redress Attack)
* **Dinamica:** Sovrapposizione di livelli/iframe trasparenti tramite CSS sopra una pagina legittima per indurre l'utente a cliccare pulsanti nascosti o intercettare la digitazione (*keystroke hijacking*).

### Variante 3: Open Redirect
* **Dinamica:** L'applicazione accetta un URL non validato nei parametri di query e reindirizza l'utente (header `Location` / codici `3xx`) verso un dominio malevolo esterno, sfruttando la fiducia nel dominio iniziale legittimo per campagne di phishing.

## 🛡️ Hardening, Mitigazione e Rilevamento

- **CSRF:** Implementare **token crittografici anti-CSRF** lato server, univoci per sessione e non predicibili, in ogni modulo/richiesta sensibile.
- **Clickjacking:** Usare la direttiva **`frame-ancestors` della Content Security Policy (CSP)** (sostituisce `X-Frame-Options`) e script di *frame-busting*.
- **Open Redirect:** Validare le destinazioni di reindirizzamento tramite allowlist.

## 🔗 Collegamenti

- **Strumenti e Comandi:** [[burp-suite]] · [[owasp-zap]]
- **Concetti correlati:** [[cross-site-scripting-xss]] · [[protocollo-http-e-gestione-sessioni]]
- **Playbook:** N/D
