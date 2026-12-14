---
tags: [tool, cybersec, network-scanning]
aliases: []
ports_protocols: [SMB/445, NetBIOS/139, LDAP/389, LDAPS/636]
privileges: "user"
opsec_noise: "Rumoroso (query SMB/RPC/LDAP multiple)"
date: 2026-12-13
---

# 🛠️ enum4linux-ng

## 📖 Descrizione e Funzionamento

**enum4linux-ng** è la riscrittura moderna in Python di `enum4linux`. Permette l'estrazione strutturata di utenti, gruppi, condivisioni, policy delle password, informazioni OS e supporto ai dialetti SMB (inclusa la verifica di SMBv1 legacy) su sistemi Windows e Samba.

## 💻 Sintassi Base / Avvio

```bash
./enum4linux-ng.py -As <host>
```

## 🚩 Opzioni, Flag e Moduli Principali

- `-A` → **All:** Esegue tutte le enumerazioni standard (utenti, gruppi, share, policy, OS).
- `-s` → **Shares/Services:** Include la verifica dettagliata delle condivisioni e dei servizi.

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Enumerazione strutturata SMB/RPC

- **Obiettivo:** Verificare dialetti SMB, null/random session, utenti via RPC, condivisioni e policy di dominio.
- **Comando:**
  ```bash
  ./enum4linux-ng.py -As 192.168.88.251
  ```
- **Output di esempio e lettura:**
  ```text
  [+] SMB is accessible on 445/tcp
  [+] Server allows session using username '', password ''
  [+] Found 2 users via 'querydispinfo'
  [+] Found 3 share(s): IPC$, print$, secret_folder
  min_pw_length: 5
  DOMAIN_PASSWORD_COMPLEX: false
  ```
  > **Analisi:** Conferma l'accesso anonimo (null session), elenca gli utenti estratti via `querydispinfo`/`enumdomusers` e mostra policy di password deboli.

## ⚠️ Note Operative, Limiti e Falsi Positivi

- **Privilegi e Requisiti:** Utente standard; Python 3.
- **Limiti e Falsi Positivi:** Alcune condivisioni possono restituire `Mapping: DENIED` se l'accesso anonimo è disabilitato su quella specifica risorsa.

## 🛡️ Rilevamento e Difesa (Blue Team)

- Disabilitare SMBv1, bloccare le *Null Session* e monitorare le query RPC anomale sulla porta 445.

## 🔗 Argomenti Correlati

- **Teoria:** [[enumerazione-e-scansione-porte]]
- **Tool correlati:** [[enum4linux]] · [[smbclient]] · [[nmap]]
- **Playbook:** [[enumerazione-attiva-rete-e-smb]]
