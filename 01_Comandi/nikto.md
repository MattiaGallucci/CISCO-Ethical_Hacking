---
tags: [tool, cybersec, web-appsec]
aliases: []
ports_protocols: [HTTP/80, HTTPS/443]
privileges: "user"
opsec_noise: "Molto Rumoroso (elevato volume di richieste HTTP ravvicinate, facilmente rilevabile da IDS/IPS)"
date: 2026-12-13
---

# 🛠️ nikto

## 📖 Descrizione e Funzionamento

**Nikto** è uno scanner di vulnerabilità web rapido ma legacy, progettato per identificare software server obsoleti, file/directory sensibili e problemi di configurazione su server HTTP/HTTPS. Supporta inoltre moduli di autenticazione per eseguire test oltre i form di login standard.

## 💻 Sintassi Base / Avvio

```bash
nikto -host <IP_o_URL>
nmap -p 80 <subnet_CIDR> -oG - | nikto -h -
```

## 🚩 Opzioni, Flag e Moduli Principali

- `-host <target>` / `-h -` → **Target:** Specifica l'host o legge i target in pipelining da `stdin` (es. output greppable di Nmap `-oG -`).
- `Moduli di autenticazione` → **Bypass login:** Supportati per testare aree protette da autenticazione. Repository: [github.com/sullo/nikto](https://github.com/sullo/nikto) | Docs: [cirt.net/nikto2-docs](https://cirt.net/nikto2-docs).

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Scansione di server web per software obsoleti e misconfigurazioni

- **Obiettivo:** Individuare rapidamente versioni obsolete di web server, directory esposte, header mancanti e configurazioni errate (anche in pipeline con Nmap).
- **Comando:**
  ```bash
  nikto -host 10.1.1.14
  nmap -p 80 10.1.1.0/24 -oG - | nikto -h -
  ```
- **Output di esempio e lettura:**
  ```text
  + Server: Apache/2.2.8 (Ubuntu) DAV/2
  + The anti-clickjacking X-Frame-Options header is not present.
  + OSVDB-877: HTTP TRACE method is active, suggesting the host is vulnerable to XST
  + /phpMyAdmin/: phpMyAdmin directory found
  ```
  > **Analisi:** Evidenzia versioni obsolete, header di sicurezza mancanti (`X-Frame-Options`, `X-XSS-Protection`, `X-Content-Type-Options`), metodi HTTP pericolosi (`TRACE`) e directory sensibili.

## ⚠️ Note Operative, Limiti e Falsi Positivi

- **Privilegi e Requisiti:** Utente standard.
- **Limiti e Falsi Positivi:** A causa dell'elevata velocità operativa, genera molto rumore sui sistemi di monitoraggio (*IDS/IPS noise*) ed è facilmente rilevabile.

## 🛡️ Rilevamento e Difesa (Blue Team)

- Configurare WAF e IDS/IPS per bloccare o limitare (*rate limiting*) picchi di richieste HTTP 404 e User-Agent tipici di scanner automatizzati.

## 🔗 Argomenti Correlati

- **Teoria:** [[enumerazione-e-scansione-porte]] · [[scansione-vulnerabilita-e-validazione]]
- **Tool correlati:** [[nmap]] · [[burp-suite]] · [[owasp-zap]]
- **Playbook:** [[enumerazione-attiva-rete-e-smb]]
