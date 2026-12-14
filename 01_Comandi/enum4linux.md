---
tags: [tool, cybersec, network-scanning]
aliases: []
ports_protocols: [SMB/445, NetBIOS/139]
privileges: "user"
opsec_noise: "Rumoroso (esegue numerose query SMB/RPC sequenziali)"
date: 2026-12-13
---

# 🛠️ enum4linux

## 📖 Descrizione e Funzionamento

**enum4linux** è uno strumento classico in Perl utilizzato per l'estrazione sistematica di informazioni da sistemi Windows e Samba tramite i protocolli SMB (445) e NetBIOS (139). Consente di enumerare workgroup/domini, sessioni nulle, informazioni OS, utenti, condivisioni, policy delle password e utenti tramite *RID cycling*.

## 💻 Sintassi Base / Avvio

```bash
enum4linux <host>
```

## 🚩 Opzioni, Flag e Moduli Principali

- `<host>` → **Target:** Indirizzo IP dell'host Windows o Samba da enumerare.
- `-v` → **Verbose:** Mostra i comandi sottostanti eseguiti (`nmblookup`, `rpcclient`, `smbclient`, ecc.).

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Enumerazione completa SMB/Samba

- **Obiettivo:** Estrarre utenti, condivisioni, SID, informazioni OS e password policy da un host SMB.
- **Comando:**
  ```bash
  enum4linux 192.168.88.251
  ```
- **Output di esempio e lettura:**
  ```text
  [+] Server 192.168.88.251 allows sessions using username '', password ''
  [+] Got OS info for 192.168.88.251 from srvinfo: Samba 4.9.5-Debian
  Sharename       Type      Comment
  secret_folder   Disk      Extremely sensitive information
  Password Complexity: Disabled
  Minimum Password Length: 5
  ```
  > **Analisi:** Verificare se sono consentite *Null Session* (`username '', password ''`), quali share sono esposte e se le policy delle password sono deboli.

## ⚠️ Note Operative, Limiti e Falsi Positivi

- **Privilegi e Requisiti:** Utente standard.
- **Limiti e Falsi Positivi:** Strumento legacy; per ambienti moderni è preferibile utilizzare [[enum4linux-ng]].

## 🛡️ Rilevamento e Difesa (Blue Team)

- Disabilitare le *Null Session* SMB/RPC, imporre *SMB Signing* e monitorare eventi di enumerazione RID cycling nei log di sicurezza.

## 🔗 Argomenti Correlati

- **Teoria:** [[enumerazione-e-scansione-porte]]
- **Tool correlati:** [[enum4linux-ng]] · [[smbclient]] · [[nmap]]
- **Playbook:** [[enumerazione-attiva-rete-e-smb]]
