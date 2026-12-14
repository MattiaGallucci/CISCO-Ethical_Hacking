---
tags: [theory, cybersec, web-appsec]
aliases: [Command Injection, LDAP Injection]
standards: [RFC 4511, OWASP]
ports_protocols: [HTTP/80, HTTPS/443, LDAP/389]
date: 2026-12-13
---

# 🧠 Command Injection e LDAP Injection

## 📖 Definizione e Principio di Funzionamento

Entrambe le vulnerabilità derivano dall'invio di input utente non sanificati a un interprete di backend (shell di sistema o server di directory LDAP).

## ⚔️ Vettori di Attacco e Varianti

### Variante 1: Command Injection
* **Dinamica:** L'applicazione passa parametri utente direttamente a una shell (`/bin/sh` o `cmd.exe`), eseguendo comandi OS con i privilegi del processo applicativo. A differenza della *Code Injection* (bug di memoria come buffer overflow), abusa della logica applicativa per invocare comandi legittimi ([OWASP Command Injection](https://www.owasp.org/index.php/Command_Injection)).
* **Esempio / Payload:** In un modulo diagnostico `ping`:
  ```text
  192.168.78.6;cat /etc/passwd
  ```

### Variante 2: LDAP Injection
* **Dinamica:** Manipolazione dei filtri di ricerca **LDAP** (RFC 4511, notazione polacca prefissa) quando l'input è concatenato direttamente nella query verso directory come Active Directory.
* **Sottovarianti:**
  - *Bypass dell'autenticazione:* Alterazione della logica booleana per aggirare la verifica password.
  - *Information Disclosure:* Aggiramento dei filtri restrittivi per enumerare utenti, gruppi e asset nel **DIT**.

## 💥 Impatto e Exploit Chaining

- **Impatto diretto:** Esecuzione di comandi arbitrari sul server OS (Command Injection) o enumerazione/modifica del DIT e bypass autenticazione (LDAP Injection).

## 🛡️ Hardening, Mitigazione e Rilevamento

- **Prevenzione / Hardening:** Evitare chiamate dirette alla shell passando input utente; usare API sicure o parametrizzazione/escaping specifico per filtri LDAP; applicare il principio del minimo privilegio sul processo web.

## 🔗 Collegamenti

- **Strumenti e Comandi:** [[burp-suite]] · [[owasp-zap]]
- **Concetti correlati:** [[sql-injection]]
- **Playbook:** N/D
