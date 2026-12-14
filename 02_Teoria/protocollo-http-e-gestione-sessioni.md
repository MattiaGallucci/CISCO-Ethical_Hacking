---
tags: [theory, cybersec, web-appsec]
aliases: [HTTP, Session Hijacking, Session Fixation, HPP, IDOR, Parameter Tampering, JWT]
standards: [RFC 7230-7235, RFC 3986, OWASP]
ports_protocols: [HTTP/80, HTTPS/443]
date: 2026-12-13
---

# 🧠 Protocollo HTTP, Gestione delle Sessioni e Autorizzazione

## 📖 Definizione e Principio di Funzionamento

Il protocollo **HTTP/1.1** (RFC 7230-7235) è **stateless**: ogni transazione si esaurisce in una richiesta e una risposta. **HTTP/2.0** è invece un protocollo binario che introduce *multiplexing*, compressione delle intestazioni (*HPACK*) e *Server Push*. Per mantenere lo stato tra richieste, le applicazioni usano **Session ID** (cookie, parametri URL, campi POST nascosti, custom header) o **JSON Web Token (JWT)**.

## ⚙️ Anatomia Tecnica e Meccanismo

### Metodi HTTP, Codici di Stato e Anatomia URL
- **Metodi:** `GET`, `HEAD`, `POST`, `PUT`, `DELETE`, `OPTIONS`, `TRACE`, `CONNECT`.
- **Codici di stato:** `1xx` (Informativi), `2xx` (Successo), `3xx` (Reindirizzamento), `4xx` (Errore Client), `5xx` (Errore Server).
- **URL:** `schema://host:porta/percorso?query_string#fragment` (il frammento `#` non viene inviato al server).
- **Cookie:** *Non persistenti* (di sessione, in memoria volatile — *best practice*) vs *Persistenti* (`Max-Age` o `Expires`, su disco; `Max-Age` ha priorità).
- **Fingerprinting Session ID:** `PHPSESSID` (PHP), `JSESSIONID` (Java/J2EE), `ASPSESSIONID`/`ASP.NET_SessionId` (ASP.NET), `CFID`/`CFTOKEN` (ColdFusion), `sid` (Node.js/custom).

## ⚔️ Vettori di Attacco e Varianti

- **Session Hijacking & Session Fixation:** Furto o fissazione del Session ID tramite *Token Prediction*, *Session Sniffing* su HTTP in chiaro, *On-Path* (*Man-in-the-Browser*), o concatenamento a SQLi/Stored XSS per mancata validazione del Session ID.
- **HTTP Parameter Pollution (HPP):** Invio di parametri duplicati (`?id=10&id=20`) sfruttando il diverso parsing tra WAF e backend (rilevabile con `[[owasp-zap]]`).
- **IDOR (Insecure Direct Object Reference):** Manipolazione diretta di ID esposti (`?invoice_id=1001` → `1002`) per escalation orizzontale/verticale.
- **Parameter Tampering & Cookie Manipulation:** Modifica di `<input type="hidden">` o scrittura dinamica di cookie da input non fidati nel DOM.

## 🛡️ Hardening, Mitigazione e Rilevamento

- **Sessioni:** Usare TLS/HTTPS su tutto il ciclo di vita, rinominare i cookie di default, generare Session ID di almeno **128 bit (16 byte)** con **CSPRNG (256 bit di entropia)**, usare cookie non persistenti con flag `HttpOnly`.
- **IDOR:** Controlli di accesso lato server per ogni richiesta e riferimenti indiretti (token temporanei per sessione).

## 🔗 Collegamenti

- **Strumenti e Comandi:** [[burp-suite]] · [[owasp-zap]] · [[tcpdump]]
- **Concetti correlati:** [[cross-site-scripting-xss]] · [[sql-injection]] · [[csrf-clickjacking-e-open-redirect]]
- **Playbook:** N/D
