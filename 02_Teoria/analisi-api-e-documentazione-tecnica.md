---
tags: [theory, cybersec, web-appsec]
aliases: [API Security, SOAP, OpenAPI, Swagger, WSDL, GraphQL, WADL]
standards: [SOAP, XSD, OpenAPI, WSDL, GraphQL, WADL, CWE-227]
ports_protocols: [HTTP/80, HTTPS/443]
date: 2026-12-13
---

# 🧠 Analisi delle API e Documentazione Tecnica

## 📖 Definizione e Principio di Funzionamento

Nell'ambito dei test applicativi e sui servizi web, la disponibilità di documentazione tecnica accurata sulle interfacce di programmazione (**API**) accelera e potenzia l'efficacia dell'analisi, consentendo al penetration tester di mappare con precisione la superficie d'attacco e i flussi di dati.

## ⚙️ Anatomia Tecnica e Meccanismo

### Standard e Framework Documentali per API
- **SOAP e XSD:** *Simple Object Access Protocol* basato su XML; struttura e tipi di dati sono definiti tramite documenti *XML Schema Definition* (XSD) ([w3.org/TR/soap](https://www.w3.org/TR/soap)).
- **Swagger e OpenAPI (OAS):** Framework moderno più diffuso per documentare API **REST** (*Representational State Transfer*), facilitando l'identificazione dei vettori d'attacco ([swagger.io](https://swagger.io); [github.com/OAI/OpenAPI-Specification](https://github.com/OAI/OpenAPI-Specification)).
- **WSDL (Web Services Description Language):** Linguaggio XML che descrive funzionalità e modalità di interazione di un web service ([w3.org/TR/wsdl20-primer](https://www.w3.org/TR/wsdl20-primer)).
- **GraphQL:** Linguaggio di interrogazione per API e runtime lato server basato su un sistema di tipi definito dall'utente ([graphql.org/learn](https://graphql.org/learn)).
- **WADL (Web Application Description Language):** Standard basato su XML per la descrizione formale delle applicazioni web ([w3.org/Submission/wadl](https://www.w3.org/Submission/wadl)).

### Risorse Complementari per l'Analisi
- **SDK / Devkit:** Kit di sviluppo software per comprendere applicazioni specializzate o piattaforme proprietarie.
- **Codice Sorgente:** Abilita analisi *white-box* approfondite.
- **Richieste Reali:** Estratte tramite proxy di intercettazione come [[burp-suite]] o [[owasp-zap]].
- **Diagrammi Architetturali:** Documentano i componenti infrastrutturali coinvolti.

## ⚔️ Vettori di Attacco e Varianti

N/D negli appunti (mappatura della superficie d'attacco tramite documentazione).

### Variante 1: Fuzzing su Segmenti URL e Parametri API
* **Dinamica:** Iniezione automatizzata e massiva di dati malformati (payload oversize, caratteri speciali, Unicode, injection) su segmenti variabili dell'URL (es. `/s/abcd/page`, `/s/dead/page`) o nel corpo delle richieste `GET`/`PUT` ([owasp.org/index.php/Fuzzing](https://www.owasp.org/index.php/Fuzzing)).
* **Classificazione:** Le debolezze derivanti dalla mancata verifica dell'autenticità dei dati nelle API sono catalogate come **CWE-227** ([cwe.mitre.org/data/definitions/227.html](https://cwe.mitre.org/data/definitions/227.html)).

## 💥 Impatto e Exploit Chaining

- **Impatto diretto:** Riduzione dei tempi di ricognizione applicativa e individuazione mirata di endpoint non protetti o mal configurati.
- **Concatenamento:** N/D

## 🛡️ Hardening, Mitigazione e Rilevamento

- **Prevenzione / Hardening:** Limitare l'esposizione pubblica di specifiche Swagger/OpenAPI o introdurre controlli di autenticazione e autorizzazione sugli endpoint documentati. Usare esclusivamente **HTTPS (TLS)**, validare tutti i parametri, isolare la logica di sicurezza, eseguire *code review* periodiche e seguire l'[OWASP REST Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html).
- **Rilevamento (Detection):** Monitorare richieste anomale o enumerazione automatica di endpoint API nei log applicativi.

## 🔗 Collegamenti

- **Strumenti e Comandi:** [[burp-suite]] · [[owasp-zap]] · [[ffuf]] · [[gobuster]] · [[feroxbuster]]
- **Concetti correlati:** [[tipologie-e-prospettive-di-penetration-test]] · [[framework-e-standard-metodologici]]
- **Playbook:** N/D
