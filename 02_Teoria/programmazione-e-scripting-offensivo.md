---
tags: [theory, cybersec, sistema-rete]
aliases: [Scripting Offensivo, Python, Bash, Ruby, PowerShell, Perl, JavaScript, Strutture Dati]
standards: []
ports_protocols: []
date: 2026-12-14
---

# 🧠 Programmazione e Scripting Offensivo

## 📖 Definizione e Principio di Funzionamento

La comprensione dei costrutti logici, delle strutture dati e dei principali linguaggi di scripting consente al penetration tester di sviluppare tool personalizzati, automatizzare la ricognizione e analizzare il codice sorgente di exploit esistenti (es. su [exploit-db.com](https://www.exploit-db.com)).

## ⚙️ Anatomia Tecnica e Meccanismo

### Costrutti Logici e Strutture Dati
- **Costrutti:** Cicli (`for`, `while`), condizionali (`if`/`elif`/`else`), operatori booleani (`AND`, `OR`, `NOT`), operatori di stringa e aritmetici.
- **Strutture dati:** **JSON** (standard per API REST), **Array**, **Dizionari** (coppie chiave/valore), **CSV**, **Liste** e **Alberi** (nodi gerarchici).
- **Modularità:** **Procedure**, **Funzioni**, **Librerie** e **Classi/Oggetti (OOP)**.

### Linguaggi Rilevanti in Cybersecurity
- **Bash:** Scripting nativo Unix-like (`.sh`), automazione e analisi log.
- **Python:** Standard per prototipazione rapida e tool offensivi ([docs.python.org/3/library](https://docs.python.org/3/library)).
- **Ruby:** Linguaggio con cui è sviluppato interamente **Metasploit** (`[[msfconsole]]`).
- **PowerShell:** Motore `.NET` per post-exploitation Windows/AD (`[[powershell]]`).
- **Perl:** Linguaggio legacy per manipolazione testi ed exploit di prima generazione (es. `searchsploit.pl | awk '{print $NF}' | grep .pl`).
- **JavaScript:** Linguaggio client-side fondamentale per **XSS** e manipolazioni DOM.

## 🔗 Collegamenti

- **Strumenti e Comandi:** [[msfconsole]] · [[powershell]] · [[searchsploit]]
- **Concetti correlati:** [[ambienti-di-laboratorio-e-virtualizzazione]] · [[cross-site-scripting-xss]]
- **Playbook:** N/D
