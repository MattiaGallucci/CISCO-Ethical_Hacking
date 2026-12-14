---
tags: [tool, cybersec, exploitation]
aliases: [THC-Hydra]
ports_protocols: [SSH/22, FTP/21, HTTP/80, SMB/445, RDP/3389, Telnet/23]
privileges: "user"
opsec_noise: "Molto Rumoroso (tentativi di login paralleli ad alta frequenza)"
date: 2026-12-14
---

# 🛠️ hydra

## 📖 Descrizione e Funzionamento

**Hydra** è uno dei più veloci brute-forcer di rete paralleli per eseguire attacchi online a dizionario contro numerosi protocolli di autenticazione (FTP, SSH, HTTP/HTTPS, SMB, RDP, Telnet, MySQL, Postgres, SNMP, VNC, ecc.).

## 💻 Sintassi Base / Avvio

```bash
hydra [-l <user> | -L <file_user>] [-p <pass> | -P <file_pass>] <servizio>://<target>
```

## 🚩 Opzioni, Flag e Moduli Principali

- `-l <user>` / `-L <file>` → **Login:** Singolo username o lista di username.
- `-p <pass>` / `-P <file>` → **Password:** Singola password o wordlist.
- `-C <file>` → **Combo:** File con coppie `login:pass`.
- `-M <file>` → **Targets:** Lista di server da attaccare.
- `-t <n>` → **Tasks:** Connessioni parallele per target (default `16`).
- `-U` → **Module help:** Dettagli sul modulo del servizio.

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Brute-force FTP con utente noto o lista di utenti

- **Obiettivo:** Individuare la password valida su un server FTP.
- **Comando:**
  ```bash
  hydra -l omar -P passwords.txt ftp://10.1.2.3
  hydra -L logins.txt -P passwords.txt ftp://10.1.2.3
  ```
- **Output di esempio e lettura:**
  ```text
  # Stampa le coppie [login][password] valide trovate sul servizio target.
  ```
  > **Analisi:** Attenzione al rischio di *account lockout* sui sistemi target.

## ⚠️ Note Operative, Limiti e Falsi Positivi

- **Privilegi e Requisiti:** Utente standard; autorizzazione esplicita nelle RoE.
- **Limiti e Falsi Positivi:** Bloccato da *account lockout*, *rate limiting* o *fail2ban*.

## 🛡️ Rilevamento e Difesa (Blue Team)

- Implementare *account lockout*, *fail2ban*, MFA e monitoraggio dei picchi di login falliti.

## 🔗 Argomenti Correlati

- **Teoria:** [[attacchi-alle-credenziali-e-exploit-chaining]]
- **Tool correlati:** [[ncrack]] · [[medusa]] · [[patator]] · [[cewl]]
- **Playbook:** [[cracking-password-offline-e-online]]
