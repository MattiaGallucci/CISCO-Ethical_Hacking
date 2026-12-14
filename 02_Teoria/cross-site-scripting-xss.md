---
tags: [theory, cybersec, web-appsec]
aliases: [XSS, Reflected XSS, Stored XSS, DOM-Based XSS, XSS Evasion]
standards: [OWASP]
ports_protocols: [HTTP/80, HTTPS/443]
date: 2026-12-13
---

# 🧠 Cross-Site Scripting (XSS)

## 📖 Definizione e Principio di Funzionamento

Il **Cross-Site Scripting (XSS)** si verifica quando un'applicazione include dati non fidati in una pagina web senza sanificazione, costringendo il browser della vittima a eseguire script malevoli (tipicamente JavaScript) nel contesto della sessione fidata.

## ⚔️ Vettori di Attacco e Varianti

1. **XSS Riflesso (Non Persistente):** Il payload nell'URL/richiesta viene riflesso immediatamente nella risposta HTTP (veicolato via phishing/link).
2. **XSS Persistente (Memorizzato / Stored):** Il payload viene salvato permanentemente sul server (DB, commenti, log) ed eseguito da ogni utente che visita la pagina.
3. **XSS basato sul DOM (DOM-Based):** Il flusso si consuma interamente lato client: codice JS legge una sorgente controllabile (es. URL/`#`) e la passa a un *sink* pericoloso (`eval()`, `innerHTML`).

### Tecniche di Evasione dei Filtri (WAF Bypass)
- Tag alternativi ed event handler: `<img src=javascript:alert('xss')>`
- Codifica US-ASCII: `¼script¾alert(¢XSS¢)¼/script¾`
- Tag `embed` con SVG codificato in Base64 (`data:image/svg+xml;base64,...`).

## 💥 Impatto e Exploit Chaining

- **Impatto diretto:** Furto di cookie/sessione (*Session Hijacking*), esecuzione di azioni per conto della vittima, form di login contraffatti, reindirizzamenti malevoli.
- **Concatenamento:** Può essere usato per agganciare il browser della vittima tramite `[[beef]]`.

## 🛡️ Hardening, Mitigazione e Rilevamento

- **Context-Aware Escaping & Auto-Escaping:** Applicare escaping specifico per contesto (HTML, Attribute, JavaScript `\uXXXX`, CSS `\XX`, URL) ed **HTML Entity Encoding** (`&`, `<`, `>`, `"`, `'`, `/`, o esadecimale `&#xHH;`). Usare librerie come **OWASP ESAPI**.
- **Controlli Browser:** Flag **`HttpOnly`** sui cookie di sessione, **`Content Security Policy (CSP)`** e header legacy `X-XSS-Protection`. Non salvare dati sensibili nel DOM.

## 🔗 Collegamenti

- **Strumenti e Comandi:** [[beef]] · [[burp-suite]] · [[owasp-zap]]
- **Concetti correlati:** [[protocollo-http-e-gestione-sessioni]] · [[csrf-clickjacking-e-open-redirect]]
- **Playbook:** N/D
