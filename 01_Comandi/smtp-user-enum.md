---
tags: [tool, cybersec, network-scanning]
aliases: []
ports_protocols: [SMTP/25]
privileges: "user"
opsec_noise: "Rumoroso (probing parallelo di nomi utente su server SMTP)"
date: 2026-12-13
---

# 🛠️ smtp-user-enum

## 📖 Descrizione e Funzionamento

**smtp-user-enum** è un'utility inclusa in Kali Linux per automatizzare l'enumerazione di account utente validi su server SMTP tramite i comandi nativi `VRFY`, `EXPN` o `RCPT TO`.

## 💻 Sintassi Base / Avvio

```bash
smtp-user-enum [opzioni] (-u <user> | -U <file_utenti>) (-t <host> | -T <file_host>)
```

## 🚩 Opzioni, Flag e Moduli Principali

- `-M <mode>` → **Metodo:** `EXPN`, `VRFY` (default) o `RCPT`.
- `-u <user>` / `-U <file>` → **Utenti:** Singolo username o file di username.
- `-t <host>` / `-T <file>` → **Target:** Singolo host o file di host SMTP.
- `-D <dominio>` → **Dominio:** Appende `@dominio` agli username (es. `-D example.com`).
- `-f <addr>` → **MAIL FROM:** Indirizzo mittente usato solo in modalità `RCPT TO` (default: `user@example.com`).
- `-p <port>` → **Porta:** Porta TCP SMTP (default: `25`).
- `-m <n>` → **Processi:** Numero massimo di processi paralleli (default: `5`).
- `-d` / `-v` → **Debug / Verbose.**

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Enumerazione utente tramite VRFY

- **Obiettivo:** Verificare l'esistenza di un account su un server SMTP.
- **Comando:**
  ```bash
  smtp-user-enum -M VRFY -u omar -t 192.168.78.8
  ```
- **Output di esempio e lettura:**
  ```text
  192.168.78.8: omar exists
  1 results. 1 queries in 1 seconds
  ```
  > **Analisi:** `exists` conferma che la casella/account è presente sul server.

## ⚠️ Note Operative, Limiti e Falsi Positivi

- **Privilegi e Requisiti:** Utente standard.
- **Limiti e Falsi Positivi:** I server SMTP moderni disabilitano `VRFY` ed `EXPN` per prevenire l'user harvesting.

## 🛡️ Rilevamento e Difesa (Blue Team)

- Disabilitare `VRFY` ed `EXPN` nella configurazione SMTP e utilizzare NGFW per bloccare tentativi di probing.

## 🔗 Argomenti Correlati

- **Teoria:** [[sicurezza-protocolli-rete-dns-snmp-smtp-ftp]]
- **Tool correlati:** [[telnet]] · [[nmap]]
- **Playbook:** N/D
