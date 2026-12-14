# 🗺️ MOC - Network e Wireless

## 🛠️ Comandi e Tool
- [[nmap]] — Port scanner e piattaforma di auditing con Nmap Scripting Engine (NSE).
- [[enum4linux]] — Strumento classico per enumerazione SMB/NetBIOS su sistemi Windows e Samba.
- [[enum4linux-ng]] — Riscrittura moderna in Python di enum4linux per enumerazione SMB/RPC/LDAP.
- [[smbclient]] — Utility CLI per interrogazione rapida delle condivisioni SMB.
- [[scapy]] — Framework Python per packet crafting, iniezione e decodifica a basso livello.
- [[tshark]] — Analizzatore di traffico a riga di comando per cattura e ispezione pacchetti.
- [[netstat]] — Utility locale per verificare porte in ascolto e PID/processi associati.
- [[smtp-user-enum]] — Enumerazione automatica utenti SMTP via VRFY/EXPN/RCPT.
- [[telnet]] — Client TCP interattivo per test manuali su servizi testuali (es. SMTP).
- [[sslstrip]] — Downgrade trasparente HTTPS -> HTTP in scenari MITM.
- [[ettercap]] — Suite MITM e DNS spoofing per credential harvesting.
- [[airmon-ng]] — Configurazione interfacce Wi-Fi in monitor mode.
- [[airodump-ng]] — Sniffer 802.11 per cattura IV WEP e 4-Way Handshake WPA/WPA2.
- [[aireplay-ng]] — Iniezione frame 802.11 (deautenticazione e ARP replay).
- [[aircrack-ng]] — Cracking offline di chiavi WEP e handshake WPA/WPA2.
- [[packetforge-ng]] — Forgiatura pacchetti wireless da file PRGA.
- [[reaver]] — Brute-force online del PIN WPS per recupero WPA-PSK.
- [[bluesnarfer]] — Estrazione dati da dispositivi Bluetooth (Bluesnarfing).
- [[proxmark3]] — Lettura e clonazione di tag/badge RFID.
- [[tcpdump]] — Sniffer di rete CLI per analisi pacchetti raw e handshake TCP.
- [[nc]] — Netcat per listener di rete, Reverse Shell e Bind Shell.
- [[socat]] — Utility di rete per relay di reverse shell multiple.
- [[trevorc2]] — Framework C2 Python che clona traffico HTTP legittimo.
- [[dnscat2]] — Tool C2 per tunneling cifrato su protocollo DNS (TXT/MX).
- [[steghide]] — Strumento di steganografia per occultamento ed estrazione dati in immagini/audio.
- [[openvas]] — Scanner di vulnerabilità infrastrutturale open-source (Greenbone).
- [[proxychains]] — Instradamento di connessioni TCP attraverso Tor o proxy SOCKS/HTTP.
- [[john]] — John the Ripper per password cracking offline multi-formato.
- [[hashcat]] — Motore di password cracking offline accelerato su GPU (OpenCL/CUDA).
- [[rcrack]] — RainbowCrack per criptanalisi offline tramite tabelle arcobaleno.
- [[hydra]] — Brute-forcer online parallelo per servizi di rete.
- [[ncrack]] — Tool ad alta velocità dell'ecosistema Nmap per brute-force online.
- [[medusa]] — Brute-forcer online modulare basato su thread paralleli.
- [[patator]] — Brute-forcer modulare in Python per protocolli complessi (SNMPv3, VPN, DB).
- [[veil]] — Framework per generazione di payload offuscati e AV evasion.
- [[gdb]] — GNU Project Debugger per analisi runtime e reverse engineering.
- [[snow]] — Steganografia testuale tramite whitespace invisibili in file ASCII.

## 🧠 Teoria e Tecniche
- [[enumerazione-e-scansione-porte]] — Metodologie di port scanning (SYN, Connect, UDP, FIN) ed enumerazione host, utenti, gruppi, share SMB e web.
- [[scansione-vulnerabilita-e-validazione]] — Funzionamento degli scanner di vulnerabilità, sfide operative, backporting e triage.
- [[sicurezza-protocolli-rete-dns-snmp-smtp-ftp]] — DNS Cache Poisoning, SNMP, SMTP Open Relay/VRFY e FTP/FTPS/SFTP.
- [[attacchi-livello-2-3-dos-e-nac]] — MITM L2/L3, POODLE, BGP Hijacking, DoS/DDoS, VLAN Hopping, DHCP e bypass NAC.
- [[sicurezza-wireless-wep-wpa-e-rf]] — Rogue AP, Evil Twin, KRACK, WPA3, FragAttacks, WPS, WEP, Bluetooth/BLE e RFID.
- [[programmazione-e-scripting-offensivo]] — Costrutti logici, strutture dati e linguaggi (Bash, Python, Ruby, PowerShell, Perl, JS).
- [[tor-proxychains-e-dns-tunneling]] — Onion Routing, ispezione traffico cifrato (ETA/pDNS) e DNS Tunneling.
- [[reverse-engineering-e-steganografia-avanzata]] — Disassemblatori, decompilatori, debugger e steganografia multimediale.

## 🎯 Playbook
- [[enumerazione-attiva-rete-e-smb]] — Flusso operativo di host discovery, port scanning ed enumerazione SMB/Web.
- [[cracking-wep-e-handshake-wpa2]] — Flusso operativo Aircrack-ng per cracking WEP e 4-Way Handshake WPA/WPA2.
- [[steganografia-ed-esfiltrazione-con-steghide]] — Occultamento ed estrazione di dati sensibili tramite steganografia.
- [[cracking-password-offline-e-online]] — Generazione wordlist (CeWL), cracking offline (John/Hashcat/rcrack) e brute-force online.
