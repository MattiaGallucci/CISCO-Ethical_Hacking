---
tags: [theory, cybersec, post-exploitation]
aliases: [C2, Command and Control, Covert Channel, Living-off-the-Land, LotL, Fileless Malware]
standards: []
ports_protocols: [HTTP/80, HTTPS/443, DNS/53, WMI, WebSockets]
date: 2026-12-14
---

# 🧠 Infrastrutture C2 e Living-off-the-Land (LotL)

## 📖 Definizione e Principio di Funzionamento

Le infrastrutture di **Comando e Controllo (C2 o CnC)** gestiscono agenti/impianti sui sistemi compromessi tramite **canali nascosti (*covert channels*)** e segnali periodici (*heartbeat* / *beaconing*). La metodologia **Living-off-the-Land (LotL)** abusa esclusivamente di binari e utility legittime già presenti sul sistema operativo, sovrapponendosi al **fileless malware** (esecuzione interamente in memoria volatile senza file su disco).

## ⚙️ Anatomia Tecnica e Meccanismo

### Architetture e Toolkit C2 (*The C2 Matrix*: [thec2matrix.com](https://www.thec2matrix.com))
- `[[socat]]`: Relay per instradare reverse shell multiple.
- **wsc2** ([github.com/Arno0x/WSC2](https://github.com/Arno0x/WSC2)): C2 Python su **WebSockets**.
- **WMImplant** ([github.com/ChrisTruncer/WMImplant](https://github.com/ChrisTruncer/WMImplant)): C2 PowerShell su **WMI** senza file su disco.
- **DropboxC2 (DBC2)** ([github.com/Arno0x/DBC2](https://github.com/Arno0x/DBC2)): Usa le API legittime di Dropbox.
- `[[trevorc2]]`: Clona traffico HTTP legittimo per mascherare i beacon.
- **Twittor** ([github.com/PaulSec/twittor](https://github.com/PaulSec/twittor)): Usa i DM di Twitter.
- `[[dnscat2]]`: Tunneling C2 cifrato su query DNS `TXT`/`MX`.

### Strumenti LotL Abusati
- **Windows:** `[[powershell]]`, **WMI** (usato anche dal ransomware *Nyeta*), suite **Sysinternals** (`[[psexec]]`), **WinRM**, `[[powersploit]]`, `[[empire]]` (esegue in memoria senza `powershell.exe`), `[[bloodhound]]`.
- **Unix-like (Linux/macOS):** Python, Bash, `[[nc]]`.

## 🛡️ Hardening, Mitigazione e Rilevamento

- Abilitare *AMSI*, *PowerShell Script Block Logging*, monitoraggio creazione servizi (`PSEXESVC`) e connessioni WMI/WinRM; ispezionare pattern di *beaconing* HTTP e tunneling DNS.

## 🔗 Collegamenti

- **Strumenti e Comandi:** [[socat]] · [[trevorc2]] · [[dnscat2]] · [[empire]] · [[powershell]] · [[powersploit]] · [[psexec]] · [[bloodhound]] · [[nc]]
- **Concetti correlati:** [[post-sfruttamento-persistenza-e-pivoting]]
- **Playbook:** N/D
