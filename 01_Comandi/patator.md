---
tags: [tool, cybersec, exploitation]
aliases: []
ports_protocols: [FTP/21, SSH/22, SMTP/25, HTTP/80, SMB/445, SNMP/161]
privileges: "user"
opsec_noise: "Rumoroso (brute-force modulare online)"
date: 2026-12-14
---

# 🛠️ patator

## 📖 Descrizione e Funzionamento

**Patator** ([github.com/lanjelot/patator](https://github.com/lanjelot/patator)) è uno strumento di brute-force modulare scritto in Python, progettato per ridurre i falsi negativi dovuti a errori di rete o timeout e supportare vettori complessi (SNMPv3, VPN, DB SQL, ZIP, Java keystore, oltre a SSH/FTP/SMB/SMTP).

## 💻 Sintassi Base / Avvio

```bash
patator <modulo> --help
```

## 🚩 Opzioni, Flag e Moduli Principali

- `ftp_login`, `ssh_login`, `telnet_login`, `smtp_login`, `smtp_vrfy`, `smtp_rcpt`, `http_fuzz`, `pop_login`, `imap_login`, `ldap_login`, `smb_login`, `smb_lookupsid`, `mssql_login`, `oracle_login`, `mysql_login`, `pgsql_login`, `vnc_login`, `snmp_login`, `unzip_pass`, `keystore_pass`, `tcp_fuzz`.

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Ispezione moduli disponibili

- **Obiettivo:** Verificare i moduli supportati da Patator.
- **Comando:**
  ```bash
  patator
  ```
- **Output di esempio e lettura:**
  ```text
  Usage: patator module --help
  Available modules: + ftp_login, + ssh_login, + smb_login, + snmp_login ...
  ```
  > **Analisi:** Ogni modulo espone parametri granulari per gestire timeout e filtri di risposta.

## ⚠️ Note Operative, Limiti e Falsi Positivi

- **Privilegi e Requisiti:** Utente standard.
- **Limiti e Falsi Positivi:** Rilevabile da IDS/WAF/fail2ban.

## 🛡️ Rilevamento e Difesa (Blue Team)

- Applicare *account lockout*, MFA e monitoraggio dei tentativi di autenticazione falliti.

## 🔗 Argomenti Correlati

- **Teoria:** [[attacchi-alle-credenziali-e-exploit-chaining]]
- **Tool correlati:** [[hydra]] · [[ncrack]] · [[medusa]]
- **Playbook:** [[cracking-password-offline-e-online]]
