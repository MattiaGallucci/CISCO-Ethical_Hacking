---
tags: [theory, cybersec, network-scanning]
aliases: [Port Scanning, Enumerazione, SMB Enumeration, RID, SID]
standards: [TCP, UDP, SMB, MSRPC]
ports_protocols: [TCP, UDP, SMB/445, NetBIOS/139, HTTP/80]
date: 2026-12-13
---

# 🧠 Enumerazione e Scansione delle Porte

## 📖 Definizione e Principio di Funzionamento

La **scansione delle porte** (*Port Scanning*) invia pacchetti sonda verso un IP di destinazione per determinare lo stato dei servizi in ascolto. L'**enumerazione** è la fase successiva della ricognizione attiva in cui si stabiliscono connessioni dirette con il target per estrarre dati strutturati: host attivi, account utente, gruppi, condivisioni di rete, applicazioni web e versioni dei servizi.

## ⚙️ Anatomia Tecnica e Meccanismo

### Metodologie di Port Scanning
1. **TCP SYN Scan (Half-Open):** Invia `SYN`; `SYN/ACK` = aperta, `RST` = chiusa, nessuna risposta = filtrata. Non completa l'handshake a 3 vie.
2. **TCP Connect Scan:** Completa l'handshake TCP tramite API di sistema; più lenta e registrata nei log.
3. **UDP Scan:** Si basa su errori `ICMP Port Unreachable` (chiusa) o assenza di risposta (`open|filtered`); influenzata dal *rate limiting* ICMP.
4. **TCP FIN Scan:** Invia pacchetti `FIN` per eludere firewall SYN; inefficace su Windows (risponde sempre `RST`).

### Enumerazione SMB (Porta TCP 445)
Nelle reti Windows/Samba, l'enumerazione sfrutta le debolezze dei messaggi di controllo SMB:
- `SMB_COM_NEGOTIATE`: Concorda dialetti e flag; può rivelare l'assenza di *SMB signing* o il supporto a password in chiaro.
- `SMB_COM_SESSION_SETUP_ANDX`: Gestisce l'autenticazione; se usa suite obsolete (Lanman, NTLM debole), i segreti possono essere intercettati o decifrati.
- **RID e SID:** L'enumerazione di utenti e gruppi estrae il **RID** (*Relative Identifier*), componente numerica del **SID** (*Security Identifier*) che identifica univocamente account e gruppi nel dominio.

## ⚔️ Vettori di Attacco e Varianti

- **Enumerazione Host:** Scansione ping (`-sn`) su perimetro esterno (entro lo *scope*) o interno.
- **Enumerazione Utenti e Gruppi:** Tramite script NSE (`smb-enum-users.nse`, `smb-enum-groups.nse`) o [[enum4linux-ng]] per preparare attacchi di *brute force* o *password spraying*.
- **Enumerazione Condivisioni:** Tramite MSRPC (`smb-enum-shares.nse`) o [[smbclient]] per individuare share con accesso anonimo (`READ/WRITE`).
- **Enumerazione Web:** Attacchi a dizionario su directory e pannelli admin (`http-enum`, [[nikto]]).

## 💥 Impatto e Exploit Chaining

- **Impatto diretto:** Mappatura completa di utenti validi, gruppi privilegiati (es. `Administrators`), share esposte e versioni software vulnerabili.
- **Concatenamento:** I dati estratti alimentano la [[scansione-vulnerabilita-e-validazione]] e gli attacchi alle credenziali.

## 🛡️ Hardening, Mitigazione e Rilevamento

- **Prevenzione / Hardening:** Disabilitare SMBv1 e le *Null Session*, imporre *SMB Signing*, limitare l'accesso alle share amministrative e rimuovere pannelli web predefiniti.
- **Rilevamento (Detection):** Monitorare con IDS/IPS e [[tshark]] i port sweep, le scansioni SYN/FIN e le query RPC/SMB ripetitive.

## 🔗 Collegamenti

- **Strumenti e Comandi:** [[nmap]] · [[enum4linux]] · [[enum4linux-ng]] · [[smbclient]] · [[nikto]] · [[scapy]] · [[tshark]]
- **Concetti correlati:** [[ricognizione-attiva-e-passiva]] · [[scansione-vulnerabilita-e-validazione]]
- **Playbook:** [[enumerazione-attiva-rete-e-smb]]
