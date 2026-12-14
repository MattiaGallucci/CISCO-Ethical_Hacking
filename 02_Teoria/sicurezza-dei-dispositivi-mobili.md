---
tags: [theory, cybersec, web-appsec]
aliases: [Mobile Security, Certificate Pinning, SSL Pinning, Sandbox, Jailbreak, Insecure Storage]
standards: [OWASP MSTG]
ports_protocols: [HTTP/80, HTTPS/443]
date: 2026-12-14
---

# 🧠 Sicurezza dei Dispositivi Mobili

## 📖 Definizione e Principio di Funzionamento

La sicurezza mobile riguarda la protezione di applicazioni e dati su **Android** e **iOS**, i quali isolano le app tramite **sandbox** regolate da **Mandatory Access Control (MAC)** e canali **IPC** (*Interprocess Communication*).

## ⚔️ Vettori di Attacco e Varianti

1. **Reverse Engineering & Analisi Sandbox:** Decompilazione dei pacchetti (`[[apkx]]`, *APK Studio*) per estrarre codice sorgente, trovare segreti o sviluppare exploit di **root/jailbreak** ([OWASP Crackmes](https://github.com/OWASP/owasp-mstg/tree/master/Crackmes)).
2. **Insecure Storage:** Implementazione errata dell'archiviazione locale (es. estrazione di chiavi/token dall'**iOS Keychain** tramite analisi statica).
3. **Bypass Autenticazione Locale e Biometrica:** Sfruttamento di falle nell'integrazione delle API biometriche/PIN tramite toolkit runtime come `[[objection]]` ([OWASP Testing Local Auth](https://github.com/OWASP/owasp-mstg/blob/master/Document/0x06f-Testing-Local-Authentication.md)).
4. **Bypass Certificate Pinning (SSL Pinning):** Elusione del pinning tramite dispositivo rooted/jailbroken e hooking dinamico (`[[frida]]`, `[[objection]]`, *SSL Kill Switch 2* [github.com/nabla-c0d3/ssl-kill-switch2](https://github.com/nabla-c0d3/ssl-kill-switch2), *Burp Suite Mobile Assistant*).
5. **Frammentazione Android & Eccesso di Privilegi:** Dispositivi non aggiornati esposti a exploit noti; app eseguite con privilegi di root o permessi sovrabbondanti.
6. **Business Logic Flaws & Smishing:** Falle logiche non rilevabili da scanner automatici; attacchi di SMS phishing.

## 🛡️ Hardening, Mitigazione e Rilevamento

- **Prevenzione / Hardening:** Ridurre al minimo lo storage locale sensibile, usare correttamente le API crittografiche hardware, implementare controlli anti-hooking/anti-tampering e principio del minimo privilegio. Eseguire SAST/DAST con `[[mobsf]]`, `[[drozer]]` e `[[needle]]`.

## 🔗 Collegamenti

- **Strumenti e Comandi:** [[drozer]] · [[needle]] · [[mobsf]] · [[frida]] · [[objection]] · [[apkx]] · [[burp-suite]] · [[ettercap]]
- **Concetti correlati:** [[business-logic-error-handling-e-race-conditions]] · [[tecniche-di-ingegneria-sociale]]
- **Playbook:** N/D
