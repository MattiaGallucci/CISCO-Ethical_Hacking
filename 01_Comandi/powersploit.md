---
tags: [tool, cybersec, windows-ad, post-exploitation]
aliases: [PowerView, PowerUp]
ports_protocols: [HTTP/80, WMI]
privileges: "user | Administrator/SYSTEM"
opsec_noise: "Medio/Furtivo (eseguito in memoria)"
date: 2026-12-14
---

# 🛠️ powersploit

## 📖 Descrizione e Funzionamento

**PowerSploit** ([github.com/PowerShellMafia/PowerSploit](https://github.com/PowerShellMafia/PowerSploit)) è una suite di moduli PowerShell per ricognizione interna, post-sfruttamento ed escalation dei privilegi. Su Kali Linux risiede in `/usr/share/windows-resources/powersploit` e viene tipicamente servito via HTTP (`python3 -m http.server 1337`) per l'esecuzione in memoria sul target.

## 💻 Sintassi Base / Avvio

```bash
sudo python3 -m http.server 1337
```

## 🚩 Opzioni, Flag e Moduli Principali

- **Iniezione ed Esecuzione:** `Invoke-DllInjection`, `Invoke-ReflectivePEInjection`, `Invoke-Shellcode`, `Invoke-WmiCommand` (C2 via WMI).
- **Evasione e Offuscamento:** `Out-EncodedCommand`, `Out-CompressedDll`, `Out-EncryptedScript`, `Remove-Comments`, `Find-AVSignature`.
- **Persistenza e Credenziali:** `Add-Persistence`, `New-UserPersistenceOption`, `New-ElevatedPersistenceOption`, `Install-SSP`, `Invoke-TokenManipulation`, `Invoke-CredentialInjection` (evita Event ID 4648), `Invoke-Mimikatz`, `Get-GPPPassword`, `Get-GPPAutologon`, `Get-VaultCredential`, `Out-Minidump` (su `lsass.exe`).
- **Raccolta e Volume:** `Get-Keystrokes`, `Get-TimedScreenshot`, `Get-MicrophoneAudio`, `Invoke-NinjaCopy` (raw NTFS), `New-VolumeShadowCopy` / `Mount-VolumeShadowCopy`.
- **Ricognizione ed Escalation:** `PowerUp` (privilege escalation locale), `PowerView` (ricognizione AD), `Invoke-Portscan`, `Get-HttpStatus`, `Invoke-ReverseDnsLookup`.
- **Distruttivi:** `Set-MasterBootRecord`, `Set-CriticalProcess` (causa BSOD alla chiusura).

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Esposizione dei moduli PowerSploit via HTTP

- **Obiettivo:** Servire gli script PowerSploit dalla macchina attaccante per il caricamento in memoria sul target.
- **Comando:**
  ```bash
  sudo python3 -m http.server 1337
  ```
- **Output di esempio e lettura:**
  ```text
  Serving HTTP on 0.0.0.0 port 1337 (http://0.0.0.0:1337/) ...
  ```
  > **Analisi:** Il target scarica ed esegue il modulo direttamente in memoria senza scrivere su disco.

## ⚠️ Note Operative, Limiti e Falsi Positivi

- **Privilegi e Requisiti:** Alcuni moduli (`Invoke-Mimikatz`, `Invoke-NinjaCopy`, `Install-SSP`) richiedono privilegi amministrativi.
- **Limiti e Falsi Positivi:** Firme note possono essere bloccate da AMSI/EDR.

## 🛡️ Rilevamento e Difesa (Blue Team)

- Abilitare AMSI, *Script Block Logging* e bloccare download HTTP/S non autorizzati da PowerShell.

## 🔗 Argomenti Correlati

- **Teoria:** [[infrastrutture-c2-e-living-off-the-land]] · [[attacchi-active-directory-e-kerberos]]
- **Tool correlati:** [[powershell]] · [[empire]] · [[mimikatz]] · [[bloodhound]]
- **Playbook:** N/D
