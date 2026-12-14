---
tags: [tool, cybersec, exploitation]
aliases: []
ports_protocols: []
privileges: "user"
opsec_noise: "Passivo (interroga il database locale offline di Exploit-DB)"
date: 2026-12-13
---

# 🛠️ searchsploit

## 📖 Descrizione e Funzionamento

**SearchSploit** è un'utility a riga di comando che interroga localmente la copia offline dell'**Exploit Database** ([exploit-db.com](http://exploit-db.com)) per individuare exploit pubblici, PoC e shellcode associati a specifici protocolli, software o versioni.

## 💻 Sintassi Base / Avvio

```bash
searchsploit <termine_di_ricerca>
```

## 🚩 Opzioni, Flag e Moduli Principali

- `<termine_di_ricerca>` → **Keyword:** Nome del protocollo, servizio o software da cercare (es. `smb`, `smtp`).

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Ricerca di exploit noti per SMB e SMTP

- **Obiettivo:** Censire gli exploit pubblici disponibili per i protocolli SMB e SMTP.
- **Comando:**
  ```bash
  searchsploit smb
  searchsploit smtp
  ```
- **Output di esempio e lettura:**
  ```text
  Microsoft Windows - 'SMBGhost' Remote Code Execution | windows/remote/48537.py
  Microsoft Windows 7/2008 R2 - 'EternalBlue' SMB...   | windows/remote/42031.py
  ```
  > **Analisi:** La colonna `Path` indica il percorso locale dello script/PoC (es. `windows/remote/42031.py`).

## ⚠️ Note Operative, Limiti e Falsi Positivi

- **Privilegi e Requisiti:** Utente standard.
- **Limiti e Falsi Positivi:** La presenza di un exploit richiede comunque verifica di applicabilità rispetto a OS, architettura e patch (es. backporting).

## 🛡️ Rilevamento e Difesa (Blue Team)

- Consultare Exploit-DB per prioritizzare il patching dei servizi esposti.

## 🔗 Argomenti Correlati

- **Teoria:** [[avvelenamento-llmnr-nbt-ns-e-smb]] · [[sicurezza-protocolli-rete-dns-snmp-smtp-ftp]]
- **Tool correlati:** [[msfconsole]]
- **Playbook:** N/D
