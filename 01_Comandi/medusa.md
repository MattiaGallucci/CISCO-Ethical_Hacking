---
tags: [tool, cybersec, exploitation]
aliases: []
ports_protocols: [SSH/22, FTP/21, HTTP/80]
privileges: "user"
opsec_noise: "Molto Rumoroso (brute-force online parallelo)"
date: 2026-12-14
---

# 🛠️ medusa

## 📖 Descrizione e Funzionamento

**Medusa** è un brute-forcer online modulare e snello basato su thread paralleli per testare credenziali contro servizi di rete (SSH, FTP, HTTP, ecc.). Installabile su Debian/Kali con `apt install medusa`.

## 💻 Sintassi Base / Avvio

```bash
medusa -u <user> -P <wordlist> -h <host> -M <modulo>
```

## 🚩 Opzioni, Flag e Moduli Principali

- `-u <user>` → **Utente:** Singolo username.
- `-P <file>` → **Password list:** Wordlist delle password.
- `-h <host>` → **Host:** IP o hostname target.
- `-M <modulo>` → **Modulo:** Servizio da attaccare (es. `ssh`).

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Brute-force SSH con Medusa

- **Obiettivo:** Verificare la password dell'utente `chris` su SSH.
- **Comando:**
  ```bash
  medusa -u chris -P my_list -h 172.18.104.166 -M ssh
  ```
- **Output di esempio e lettura:**
  ```text
  ACCOUNT FOUND: [ssh] Host: 172.18.104.166 User: chris Password: password123 [SUCCESS]
  ```
  > **Analisi:** `[SUCCESS]` indica le credenziali valide trovate.

## ⚠️ Note Operative, Limiti e Falsi Positivi

- **Privilegi e Requisiti:** Utente standard.
- **Limiti e Falsi Positivi:** Rilevabile da IDS/fail2ban.

## 🛡️ Rilevamento e Difesa (Blue Team)

- Usare autenticazione a chiave su SSH, MFA e lockout policy.

## 🔗 Argomenti Correlati

- **Teoria:** [[attacchi-alle-credenziali-e-exploit-chaining]]
- **Tool correlati:** [[hydra]] · [[ncrack]] · [[patator]]
- **Playbook:** [[cracking-password-offline-e-online]]
