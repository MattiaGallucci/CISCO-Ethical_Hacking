---
tags: [tool, cybersec, network-scanning]
aliases: [Nmap Scripting Engine, NSE]
ports_protocols: [TCP, UDP, ICMP, SMB/445, HTTP/80]
privileges: "user (-sT) | root/sudo (-sS, -sU, -sF, raw sockets)"
opsec_noise: "Medio/Rumoroso (configurabile da -T0 paranoico a -T5 folle)"
date: 2026-12-13
---

# 🛠️ nmap

## 📖 Descrizione e Funzionamento

**Nmap** è lo strumento di riferimento per la scansione delle porte, l'individuazione degli host e il fingerprinting dei servizi e dei sistemi operativi. Grazie all'**Nmap Scripting Engine (NSE)**, automatizza attività avanzate di enumerazione (SMB, HTTP, DNS) e rilevamento delle vulnerabilità.

## 💻 Sintassi Base / Avvio

```bash
nmap [tipo_scansione] [opzioni] <target>
```

## 🚩 Opzioni, Flag e Moduli Principali

- `-sS` → **TCP SYN Scan (Half-Open):** Invia solo `SYN`; `SYN/ACK` = aperta, `RST` = chiusa, nessuna risposta = filtrata. Non completa l'handshake a 3 vie (richiede `root`).
- `-sT` → **TCP Connect Scan:** Usa le API di sistema per completare l'handshake TCP. Default senza privilegi di root; più lenta e facilmente rilevabile nei log.
- `-sU` → **UDP Scan:** Verifica porte UDP tramite errori `ICMP Port Unreachable` (chiusa) o assenza di risposta (`open|filtered`). Soggetta a rate-limiting ICMP.
- `-sF` → **TCP FIN Scan:** Invia pacchetti `FIN` per eludere firewall SYN; `RST` = chiusa, nessuna risposta = `open|filtered`. Inefficace su Windows (risponde sempre `RST`).
- `-sn` → **Host Discovery (ex `-sP`):** Mappa gli host attivi senza scansionare le porte (invia ICMP echo, TCP SYN 443, TCP ACK 80, ICMP timestamp).
- `-p <porte>` → **Specifica porte:** Estende o limita l'intervallo di porte (default: 1000 porte più comuni).
- `-T0` .. `-T5` → **Modelli di Timing:** `-T0` (Paranoico) e `-T1` (Furtivo) per evasione IDS; `-T2` (Educato); `-T3` (Normale, default); `-T4` (Aggressivo); `-T5` (Folle).
- `-sC` → **Script di Default:** Esegue la suite di script NSE predefiniti sulle porte aperte.
- `-sV` → **Service Version Detection:** Identifica la versione esatta dei servizi tramite banner grabbing e probe.
- `--script=<nome>` / `--script-args <args>` → **Esecuzione script NSE:**
  - `smb-enum-users.nse`: Enumera gli account utente via SMB (445).
  - `smb-enum-groups.nse`: Enumera gruppi e membri con relativi RID.
  - `smb-enum-shares.nse`: Enumera le condivisioni di rete via MSRPC.
  - `smb-enum-processes.nse`: Mappa i processi/servizi attivi su host Windows via SMB.
  - `http-enum`: Attacco a dizionario su directory e pannelli admin web.
  - `snmp-brute.nse`, `snmp-info.nse`, `snmp-sysdescr.nse`, `snmp-ios-config.nse`, `snmp-win32-*`: Script NSE per enumerazione SNMP (UDP 161) e brute-force delle community string (in `/usr/share/nmap/scripts`).
  - `smtp-open-relay.nse`: Verifica se un server SMTP (TCP 25) è configurato come Open Relay ([svn.nmap.org/nmap/scripts/smtp-open-relay.nse](https://svn.nmap.org/nmap/scripts/smtp-open-relay.nse)).

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Scansione SYN e individuazione host

- **Obiettivo:** Identificare gli host attivi in una subnet e mappare le porte TCP aperte in modalità semiaperta.
- **Comando:**
  ```bash
  sudo nmap -sn 192.168.88.0/24
  sudo nmap -sS 192.168.88.251
  ```
- **Output di esempio e lettura:**
  ```text
  PORT     STATE SERVICE
  22/tcp   open  ssh
  80/tcp   open  http
  445/tcp  open  microsoft-ds
  ```
  > **Analisi:** `open` indica un servizio in ascolto pronto a ricevere connessioni.

### 2. Enumerazione SMB e Web tramite script NSE

- **Obiettivo:** Estrarre utenti, gruppi, condivisioni SMB e directory web esposte.
- **Comando:**
  ```bash
  nmap --script smb-enum-users.nse 192.168.88.251
  nmap --script smb-enum-groups.nse --script-args smbusername=user,smbpass=pass 192.168.56.3
  nmap --script smb-enum-shares.nse -p 445 192.168.88.251
  nmap -sV --script=http-enum -p 80 192.168.88.251
  ```
- **Output di esempio e lettura:**
  ```text
  | smb-enum-shares:
  |   \\192.168.88.251\IPC$: Anonymous access: READ/WRITE
  | http-enum:
  |   /admin/: Possible admin folder
  ```
  > **Analisi:** Evidenzia condivisioni accessibili in lettura/scrittura anonima e percorsi web sensibili (`/admin/`), oltre alla versione esatta del server web (`nginx 1.17.2`).

### 3. Verifica SMTP Open Relay e fingerprinting FTP

- **Obiettivo:** Controllare se un server SMTP accetta inoltri non autenticati e identificare la versione del demone FTP.
- **Comando:**
  ```bash
  nmap --script smtp-open-relay.nse 10.1.2.14
  nmap -sV 172.16.20.136
  ```
- **Output di esempio e lettura:**
  ```text
  25/tcp open smtp
  |_smtp-open-relay: Server is an open relay (16/16 tests)
  21/tcp open ftp vsftpd 3.0.3
  ```
  > **Analisi:** `Server is an open relay` conferma la vulnerabilità di relay aperto; `-sV` identifica `vsftpd 3.0.3`.

## ⚠️ Note Operative, Limiti e Falsi Positivi

- **Privilegi e Requisiti:** `-sS`, `-sU`, `-sF` richiedono `root`/`sudo` per raw socket.
- **Limiti e Falsi Positivi:** `-sF` non funziona su Windows. Dispositivi fragili (stampanti, IoT) possono subire crash con scansioni aggressive (`-T4`/`-T5`).

## 🛡️ Rilevamento e Difesa (Blue Team)

- Configurare IDS/IPS per rilevare port sweep e scansioni SYN/FIN anomale; limitare il rate-limiting ICMP e applicare segmentazione di rete.

## 🔗 Argomenti Correlati

- **Teoria:** [[enumerazione-e-scansione-porte]] · [[scansione-vulnerabilita-e-validazione]] · [[sicurezza-protocolli-rete-dns-snmp-smtp-ftp]]
- **Tool correlati:** [[enum4linux-ng]] · [[smbclient]] · [[scapy]] · [[nikto]]
- **Playbook:** [[enumerazione-attiva-rete-e-smb]]
