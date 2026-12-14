---
tags: [tool, cybersec, network-scanning]
aliases: []
ports_protocols: [SMB/445, NetBIOS/139]
privileges: "user"
opsec_noise: "Medio (connessione diretta per listare le share)"
date: 2026-12-13
---

# 🛠️ smbclient

## 📖 Descrizione e Funzionamento

**smbclient** è un'utility nativa a riga di comando utilizzata per interrogare rapidamente le condivisioni SMB esposte da un host remoto senza avviare sessioni di scansione pesanti.

## 💻 Sintassi Base / Avvio

```bash
smbclient -L //<host>
```

## 🚩 Opzioni, Flag e Moduli Principali

- `-L //<host>` → **List shares:** Elenca le condivisioni disponibili sull'host specificato.

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Enumerazione rapida delle condivisioni SMB

- **Obiettivo:** Ottenere l'elenco delle cartelle condivise e dei relativi commenti su un server Samba/Windows.
- **Comando:**
  ```bash
  smbclient -L \\192.168.88.251
  ```
- **Output di esempio e lettura:**
  ```text
  Sharename       Type       Comment
  ---------       ----       -------
  print$          Disk       Printer Drivers
  secret_folder   Disk       Extremely sensitive information
  IPC$            IPC        IPC Service (Samba 4.9.5-Debian)
  ```
  > **Analisi:** Identifica condivisioni di tipo `Disk` potenzialmente interessanti (es. `secret_folder`) e la versione di Samba esposta.

## ⚠️ Note Operative, Limiti e Falsi Positivi

- **Privilegi e Requisiti:** Utente standard.
- **Limiti e Falsi Positivi:** L'elenco delle share non garantisce automaticamente l'accesso in lettura/scrittura ai file contenuti.

## 🛡️ Rilevamento e Difesa (Blue Team)

- Limitare l'accesso anonimo alle condivisioni SMB e monitorare i tentativi di connessione alle share amministrative.

## 🔗 Argomenti Correlati

- **Teoria:** [[enumerazione-e-scansione-porte]]
- **Tool correlati:** [[enum4linux]] · [[enum4linux-ng]] · [[nmap]]
- **Playbook:** [[enumerazione-attiva-rete-e-smb]]
