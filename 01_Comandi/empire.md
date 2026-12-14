---
tags: [tool, cybersec, post-exploitation, windows-ad]
aliases: [PowerShell Empire]
ports_protocols: []
privileges: "user (su agente compromesso)"
opsec_noise: "Medio/Furtivo (esecuzione in memoria tramite agenti PowerShell/Python)"
date: 2026-12-13
---

# 🛠️ empire

## 📖 Descrizione e Funzionamento

**Empire** ([github.com/BC-SECURITY/Empire](https://github.com/BC-SECURITY/Empire), originariamente [github.com/EmpireProject/Empire](https://github.com/EmpireProject/Empire)) è un framework di post-sfruttamento basato su agenti PowerShell e Python. Viene utilizzato per automatizzare attacchi avanzati in ambienti Active Directory, tra cui la generazione di **Golden Ticket** tramite l'integrazione con `Invoke-Mimikatz`. Esegue gli agenti PowerShell direttamente in memoria **senza invocare `powershell.exe`**, eludendo il monitoraggio dell'eseguibile.

## 💻 Sintassi Base / Avvio

```bash
(Empire) > use module <percorso_modulo>
```

## 🚩 Opzioni, Flag e Moduli Principali

- `powershell/credentials/mimikatz/golden_ticket` → **Golden Ticket:** Genera un Golden Ticket utilizzando l'hash NTLM dell'account `krbtgt` e lo inietta in memoria. Opzioni: `user`, `domain`, `sid`, `krbtgt`, `groups`, `id` (default 500), `endin` (default 10 anni), `Agent`.
- `python/collection/osx/webcam` → **Webcam macOS:** Cattura uno snapshot dalla webcam di un host macOS tramite `ImageSnap` (opzioni: `TempDir`, `Agent`).

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Configurazione del modulo Golden Ticket

- **Obiettivo:** Impersonare qualsiasi utente (es. Administrator, ID 500) nel dominio tramite TGT falsificato.
- **Comando:**
  ```text
  (Empire) > use module powershell/credentials/mimikatz/golden_ticket
  (Empire: powershell/credentials/mimikatz/golden_ticket) > options
  ```
- **Output di esempio e lettura:**
  ```text
  Name: Invoke-Mimikatz Golden Ticket
  NeedsAdmin: False | OpsecSafe: True | Language: powershell
  ```
  > **Analisi:** Non richiede privilegi locali di amministratore per iniettare il ticket una volta ottenuto l'hash `krbtgt`.

## ⚠️ Note Operative, Limiti e Falsi Positivi

- **Privilegi e Requisiti:** Richiede un agente attivo sul target e l'hash NTLM dell'account `krbtgt`.
- **Limiti e Falsi Positivi:** N/D

## 🛡️ Rilevamento e Difesa (Blue Team)

- Monitorare l'esecuzione di PowerShell (Script Block Logging), ruotare periodicamente la password dell'account `krbtgt` (due volte) in caso di sospetta compromissione.

## 🔗 Argomenti Correlati

- **Teoria:** [[attacchi-active-directory-e-kerberos]] · [[infrastrutture-c2-e-living-off-the-land]]
- **Tool correlati:** [[mimikatz]] · [[powersploit]] · [[powershell]]
- **Playbook:** N/D
