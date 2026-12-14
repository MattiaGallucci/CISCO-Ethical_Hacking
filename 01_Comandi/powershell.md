---
tags: [tool, cybersec, windows-ad, post-exploitation]
aliases: [Windows PowerShell]
ports_protocols: [WinRM/5985, WinRM/5986, HTTP/80]
privileges: "user | Administrator/SYSTEM (per firewall, WinRM, HKLM)"
opsec_noise: "Medio (monitorato da Script Block Logging / AMSI)"
date: 2026-12-14
---

# 🛠️ powershell

## 📖 Descrizione e Funzionamento

**Windows PowerShell** è una shell avanzata e un motore di scripting basato su oggetti e `.NET`, integrato nativamente in Windows. In fase di post-sfruttamento è uno dei principali vettori **Living-off-the-Land (LotL)** per enumerare il sistema, eseguire ping sweep/port scan, scaricare payload, modificare il registro (`HKLM:\`) e abilitare la persistenza tramite **WinRM**.

## 💻 Sintassi Base / Avvio

```powershell
powershell.exe [opzioni] <comando>
```

## 🚩 Opzioni, Flag e Moduli Principali

- `Get-ChildItem` (`ls`, `dir`), `Copy-Item` (`cp`), `Move-Item` (`mv`), `Get-Content` (`cat`), `Get-Location` (`pwd`) → **Gestione file.**
- `Select-String -path c:\users\*.txt -pattern password` → **Ricerca pattern:** Cerca stringhe sensibili nei file.
- `Get-Process` (`ps`), `Get-Service`, `Get-HotFix`, `Get-Command` → **Enumerazione processi, servizi e patch.**
- `(New-Object System.Net.WebClient).DownloadFile("<url>", "<file>")` → **Download HTTP.**
- `Get-NetFirewallRule -all` / `New-NetFirewallRule -Action Allow -DisplayName <nome> -RemoteAddress <IP>` → **Gestione Firewall.**
- `Enable-PSRemoting -SkipNetworkProfileCheck -Force` → **Persistenza WinRM:** Avvia WinRM al boot e crea regola firewall inbound.

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Ping sweep e port scan TCP nativi in PowerShell

- **Obiettivo:** Mappare host attivi e porte TCP aperte (1-1024) senza tool esterni.
- **Comando:**
  ```powershell
  1..255 | % {echo "10.1.2.$_"; ping -n 1 -w 100 10.1.2.$_ | Select-String ttl}
  1..1024 | % {echo ((new-object Net.Sockets.TcpClient).Connect("10.1.2.3",$_)) "Port $_ is open!"} 2>$null
  ```
- **Output di esempio e lettura:**
  ```text
  Port 80 is open!
  ```
  > **Analisi:** Restituisce le porte TCP raggiungibili sull'host target.

## ⚠️ Note Operative, Limiti e Falsi Positivi

- **Privilegi e Requisiti:** `Enable-PSRemoting` e `New-NetFirewallRule` richiedono privilegi amministrativi.
- **Limiti e Falsi Positivi:** L'esecuzione di `powershell.exe` è strettamente monitorata da EDR e *Script Block Logging*.

## 🛡️ Rilevamento e Difesa (Blue Team)

- Abilitare *PowerShell Script Block Logging*, *AMSI* e *Constrained Language Mode*; monitorare regole firewall e attivazioni WinRM non autorizzate.

## 🔗 Argomenti Correlati

- **Teoria:** [[infrastrutture-c2-e-living-off-the-land]] · [[post-sfruttamento-persistenza-e-pivoting]]
- **Tool correlati:** [[powersploit]] · [[empire]] · [[psexec]]
- **Playbook:** N/D
