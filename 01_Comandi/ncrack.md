---
tags: [tool, cybersec, exploitation]
aliases: []
ports_protocols: [SSH/22, FTP/21, RDP/3389, HTTP/80]
privileges: "user"
opsec_noise: "Molto Rumoroso (brute-force online ad alta velocità)"
date: 2026-12-14
---

# 🛠️ ncrack

## 📖 Descrizione e Funzionamento

**Ncrack** ([nmap.org/ncrack](https://nmap.org/ncrack)) è uno strumento ad alta velocità dell'ecosistema Nmap progettato per il brute-forcing online delle credenziali di autenticazione su ampi intervalli di rete.

## 💻 Sintassi Base / Avvio

```bash
ncrack -p <porta> --user <user> -P <wordlist> <target>
```

## 🚩 Opzioni, Flag e Moduli Principali

- `-p <porta>` → **Porta:** Specifica la porta del servizio (es. `22` per SSH).
- `--user <user>` → **Utente:** Nome utente target.
- `-P <file>` → **Wordlist:** File delle password.

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Brute-force su servizio SSH

- **Obiettivo:** Trovare la password dell'utente `chris` su SSH (porta 22).
- **Comando:**
  ```bash
  ncrack -p 22 --user chris -P my_list 172.18.104.166
  ```
- **Output di esempio e lettura:**
  ```text
  Discovered credentials for ssh on 172.18.104.166 22/tcp:
  172.18.104.166 22/tcp ssh: 'chris' 'password123'
  ```
  > **Analisi:** Riporta le credenziali valide scoperte in chiaro.

## ⚠️ Note Operative, Limiti e Falsi Positivi

- **Privilegi e Requisiti:** Utente standard.
- **Limiti e Falsi Positivi:** Soggetta a rate-limiting, lockout e blocchi IPS.

## 🛡️ Rilevamento e Difesa (Blue Team)

- Disabilitare l'autenticazione via password su SSH (usare chiavi pubbliche) e attivare *fail2ban*.

## 🔗 Argomenti Correlati

- **Teoria:** [[attacchi-alle-credenziali-e-exploit-chaining]]
- **Tool correlati:** [[hydra]] · [[medusa]] · [[nmap]]
- **Playbook:** [[cracking-password-offline-e-online]]
