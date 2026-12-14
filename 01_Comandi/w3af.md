---
tags: [tool, cybersec, web-appsec]
aliases: [Web Application Attack and Audit Framework]
ports_protocols: [HTTP/80, HTTPS/443]
privileges: "user"
opsec_noise: "Rumoroso (scansione attiva e audit applicativo)"
date: 2026-12-14
---

# 🛠️ w3af

## 📖 Descrizione e Funzionamento

**w3af** (*Web Application Attack and Audit Framework*, [github.com/andresriancho/w3af](https://github.com/andresriancho/w3af)) è uno scanner open-source modulare per identificare e sfruttare vulnerabilità delle applicazioni web. La sua architettura si basa su plugin categorizzati in `crawl`, `audit`, `bruteforce`, `mangle`, `evasion`, `infrastructure`, `auth`, `grep`, `output`.

## 💻 Sintassi Base / Avvio

```bash
w3af_console
```

## 🚩 Opzioni, Flag e Moduli Principali

- `plugins` → **Menu plugin:** Configura e abilita i plugin (`list audit`, `audit sqli`, `audit xss`, `audit lfi`, `audit rfi`, `audit os_commanding`, `audit csrf`, ecc.).
- `target` → **Target:** Imposta l'URL bersaglio (`set target http://...`).
- `start` / `exploit` / `kb` → **Esecuzione:** Avvia la scansione, sfrutta le falle o consulta la Knowledge Base.

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Configurazione ed esecuzione di un audit SQLi

- **Obiettivo:** Abilitare il plugin `sqli` e avviare la scansione su un target web.
- **Comando:**
  ```text
  w3af>>> plugins
  w3af/plugins>>> audit sqli
  w3af/plugins>>> back
  w3af>>> target
  w3af/config:target>>> set target http://10.1.1.14
  w3af/config:target>>> back
  w3af>>> start
  ```
- **Output di esempio e lettura:**
  ```text
  The configuration has been saved.
  ```
  > **Analisi:** Esegue i controlli del plugin selezionato e popola la Knowledge Base (`kb`).

## ⚠️ Note Operative, Limiti e Falsi Positivi

- **Privilegi e Requisiti:** Utente standard; autorizzazione nello *scope*.
- **Limiti e Falsi Positivi:** Validare manualmente i risultati nella `kb`.

## 🛡️ Rilevamento e Difesa (Blue Team)

- Monitorare i log WAF/web server per pattern di scansione automatizzata.

## 🔗 Argomenti Correlati

- **Teoria:** [[sql-injection]] · [[cross-site-scripting-xss]]
- **Tool correlati:** [[owasp-zap]] · [[nikto]] · [[sqlmap]]
- **Playbook:** N/D
