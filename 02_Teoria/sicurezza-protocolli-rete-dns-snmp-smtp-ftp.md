---
tags: [theory, cybersec, network-scanning]
aliases: [DNS Cache Poisoning, SNMP, SMTP Open Relay, FTP, FTPS, SFTP]
standards: [FIPS 140-2]
ports_protocols: [DNS/53, SNMP/161, SMTP/25, SMTP/465, SMTP/587, POP3/110, POP3S/995, IMAP/143, IMAPS/993, FTP/21]
date: 2026-12-13
---

# 🧠 Sicurezza dei Protocolli di Rete: DNS, SNMP, SMTP e FTP

## 📖 Definizione e Principio di Funzionamento

I protocolli applicativi infrastrutturali (**DNS**, **SNMP**, **SMTP**, **FTP**) costituiscono bersagli primari quando configurati con impostazioni legacy, in chiaro o prive di autenticazione.

## ⚙️ Anatomia Tecnica e Meccanismo

### 1. DNS Cache Poisoning
Iniezione di record contraffatti nella cache di un resolver DNS per dirottare il traffico delle vittime verso server clonati dell'attaccante (spesso combinato con ingegneria sociale).

### 2. SNMP (UDP 161)
Architettura agente/manager per il monitoraggio dei dispositivi. *Community string* deboli consentono l'estrazione di configurazioni, interfacce e processi (es. tramite script NSE `snmp-*` o `snmp-check`).

### 3. SMTP (TCP 25, 465 deprecata, 587 STARTTLS)
- **Open Relay:** Server che inoltra email da qualsiasi mittente a qualsiasi destinatario senza autenticazione (verificabile con `nmap --script smtp-open-relay.nse`).
- **Enumerazione:** Comandi `VRFY` ed `EXPN` (testabili con `[[telnet]]` o `[[smtp-user-enum]]`) rivelano caselle di posta valide.

### 4. FTP (TCP 21)
Trasmette credenziali e dati in chiaro. L'**autenticazione anonima** può essere abusata come *staging area* per malware o esfiltrazione.

## ⚔️ Vettori di Attacco e Varianti

- **DNS Spoofing / Cache Poisoning:** Dirottamento verso server HTTP malevoli.
- **SMTP User Harvesting & Relay Abuse:** Invio di phishing/spam attraverso relay aperti.
- **FTP Anonymous Access:** Accesso in lettura/scrittura non autenticato (`auxiliary/scanner/ftp/anonymous`).

## 💥 Impatto e Exploit Chaining

- **Impatto diretto:** Intercettazione credenziali in chiaro, dirottamento traffico, invio di phishing interno, esfiltrazione dati.
- **Concatenamento:** Un DNS poisoning o un SMTP Open Relay potenziano campagne di [[tecniche-di-ingegneria-sociale]].

## 🛡️ Hardening, Mitigazione e Rilevamento

- **DNS:** Aggiornare a **BIND 9.5.0+** (randomizzazione porte sorgente), limitare query ricorsive e adottare **DNSSEC**.
- **SMTP:** Disabilitare `VRFY`/`EXPN`, chiudere gli Open Relay e usare NGFW.
- **FTP:** Migrare a **FTPS** o **SFTP** con **AES** e **SHA-2** (disabilitando Blowfish, DES, MD5, SHA-1), applicare MFA, limitare i privilegi sul filesystem e seguire **FIPS 140-2**.

## 🔗 Collegamenti

- **Strumenti e Comandi:** [[nmap]] · [[smtp-user-enum]] · [[telnet]] · [[msfconsole]] · [[searchsploit]]
- **Concetti correlati:** [[pharming-e-manipolazione-dns]] · [[enumerazione-e-scansione-porte]]
- **Playbook:** N/D
