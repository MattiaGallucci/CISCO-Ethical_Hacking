---
tags: [tool, cybersec, post-exploitation, windows-ad]
aliases: []
ports_protocols: []
privileges: "root/sudo (SYSTEM/Administrator su target Windows)"
opsec_noise: "Rumoroso (rilevato da EDR/AV se eseguito su disco; più furtivo in memoria)"
date: 2026-12-13
---

# 🛠️ mimikatz

## 📖 Descrizione e Funzionamento

**Mimikatz** ([github.com/gentilkiwi/mimikatz](https://github.com/gentilkiwi/mimikatz)) è lo strumento di riferimento per l'estrazione di hash NTLM, ticket Kerberos e password in chiaro dalla memoria di sistema Windows (processo `lsass.exe`). È integrato nativamente in **Metasploit** (`[[msfconsole]]`) e **Empire** (`[[empire]]`) per operare interamente in memoria senza lasciare tracce su disco.

## 💻 Sintassi Base / Avvio

```bash
N/D negli appunti (eseguito come modulo in Metasploit/Empire o binario su Windows)
```

## 🚩 Opzioni, Flag e Moduli Principali

- `powershell/credentials/mimikatz/golden_ticket` (via Empire) → **Golden Ticket:** Genera e inietta in memoria un TGT fraudolento usando l'hash KRBTGT.

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Estrazione credenziali e generazione Golden Ticket

- **Obiettivo:** Estrarre hash da `lsass.exe` per attacchi Pass-the-Hash/Kerberoasting o generare un Golden Ticket.
- **Comando:**
  ```text
  N/D negli appunti (vedi [[empire]] per il modulo golden_ticket)
  ```
- **Output di esempio e lettura:**
  ```text
  N/D negli appunti
  ```
  > **Analisi:** N/D negli appunti

## ⚠️ Note Operative, Limiti e Falsi Positivi

- **Privilegi e Requisiti:** Richiede privilegi amministrativi / `SYSTEM` sul sistema Windows compromesso.
- **Limiti e Falsi Positivi:** Altamente monitorato da soluzioni AV/EDR moderne.

## 🛡️ Rilevamento e Difesa (Blue Team)

- Abilitare *Credential Guard*, proteggere il processo `lsass.exe` (RunAsPPL), monitorare accessi anomali a `lsass.exe` e limitare i privilegi di amministratore locale.

## 🔗 Argomenti Correlati

- **Teoria:** [[attacchi-active-directory-e-kerberos]]
- **Tool correlati:** [[msfconsole]] · [[empire]] · [[responder]]
- **Playbook:** N/D
