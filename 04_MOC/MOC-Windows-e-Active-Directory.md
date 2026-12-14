# 🗺️ MOC - Windows e Active Directory

## 🛠️ Comandi e Tool
- [[responder]] — Avvelenamento LLMNR/NBT-NS per cattura hash NTLMv2.
- [[mimikatz]] — Estrazione hash e credenziali da `lsass.exe` e generazione ticket Kerberos.
- [[empire]] — Framework di post-sfruttamento PowerShell/Python (modulo Golden Ticket).
- [[powershell]] — Shell Windows e motore di scripting LotL (enumerazione, ping sweep, WinRM).
- [[powersploit]] — Suite PowerShell per post-sfruttamento, iniezione in memoria, PowerUp e PowerView.
- [[bloodhound]] — Mappatura tramite teoria dei grafi degli attack path in Active Directory e Azure.
- [[psexec]] — Utility Sysinternals per esecuzione remota su SMB e privilegi SYSTEM.

## 🧠 Teoria e Tecniche
- [[avvelenamento-llmnr-nbt-ns-e-smb]] — LLMNR/NBT-NS poisoning, Workgroup vs Dominio ed EternalBlue (MS17-010).
- [[attacchi-active-directory-e-kerberos]] — Pass-the-Hash, Kerberos (AS/TGS/TGT), Golden/Silver Ticket, delega e Kerberoasting.
- [[post-sfruttamento-persistenza-e-pivoting]] — Persistenza (Scheduled Tasks, WinRM, Bind/Reverse Shell), pivoting, RDP, escalation e cleanup NIST SP 800-88.
- [[infrastrutture-c2-e-living-off-the-land]] — Architetture C2 (TrevorC2, DNSCat2, socat), fileless malware e tecniche LotL.
