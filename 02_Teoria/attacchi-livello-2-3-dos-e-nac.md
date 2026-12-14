---
tags: [theory, cybersec, network-scanning]
aliases: [MITM, On-Path, ARP Poisoning, VLAN Hopping, NAC, MAB, BGP Hijacking, DoS, DDoS, POODLE, DHCP Starvation]
standards: [802.1X, 802.1Q]
ports_protocols: [ARP, STP, BGP, DHCP, TCP, UDP]
date: 2026-12-13
---

# 🧠 Attacchi di Livello 2/3, DoS/DDoS, VLAN Hopping e Bypass NAC

## 📖 Definizione e Principio di Funzionamento

Gli attacchi all'infrastruttura di rete colpiscono i meccanismi di commutazione (**Livello 2**), instradamento (**Livello 3**), disponibilità (**DoS/DDoS**) e controllo degli accessi (**NAC**).

## ⚙️ Anatomia Tecnica e Meccanismo & Vettori d'Attacco

### 1. Attacchi On-Path (MITM) e Downgrade
- **Livello 2:** **ARP Poisoning** (associazione MAC attaccante all'IP del gateway), **MAC Spoofing**, manipolazione **STP** (inserimento switch non autorizzato per diventare *Root Switch*).
- **Livello 3 & Downgrade:** Inserimento di *rogue router*, `[[sslstrip]]` (HTTPS → HTTP) e attacchi di downgrade crittografico come **POODLE** (forzatura a SSL 3.0).
- **BGP Hijacking:** Annuncio di prefissi IP non assegnati o rotte più specifiche per dirottare il traffico tra Sistemi Autonomi (AS).

### 2. DoS, DDoS, Botnet e Amplificazione
- **DoS Diretti:** **SYN flood** (esaurimento connessioni pendenti), **buffer overflow** per crash applicativi, abuso economico su Cloud.
- **Botnet:** Reti di dispositivi compromessi controllati via **C2/CnC**.
- **Reflected & Amplification:** Spoofing dell'IP vittima su **UDP** (es. **DNS open resolver** o NTP) per generare risposte massive verso la vittima.

### 3. NAC (802.1X), VLAN Hopping (802.1Q) e DHCP
- **Bypass NAC via MAB:** *MAC Authentication Bypass* permette l'accesso a dispositivi senza 802.1X tramite whitelist MAC; l'attaccante esegue **MAC spoofing** per accedere alla VLAN.
- **VLAN Hopping:**
  1. *Switch Spoofing:* Emulazione di trunk tramite **DTP** (*Dynamic Trunking Protocol*).
  2. *Double Tagging (802.1Q):* Doppio tag (esterno = VLAN nativa, interno = VLAN vittima).
- **Attacchi DHCP:** **DHCP Starvation** (esaurimento pool IP con MAC spoofati) seguito da **Rogue DHCP Server** (fornitura di gateway/DNS malevoli).

## 💥 Impatto e Exploit Chaining

- **Impatto diretto:** Intercettazione traffico, bypass della segmentazione di rete, interruzione totale dei servizi.
- **Concatenamento:** DHCP Starvation + Rogue DHCP → MITM (`[[ettercap]]` / `[[sslstrip]]`).

## 🛡️ Hardening, Mitigazione e Rilevamento

- **Hardening Switch L2:** VLAN nativa dedicata (non VLAN 1), porte terminali forzate in `access` con **DTP disabilitato**, **Port Security**, **DAI** (*Dynamic ARP Inspection*), **BPDU Guard / Root Guard**, **IP Source Guard**, **DHCP Snooping**, **802.1X**, **Storm Control** (contro *Packet Storm*) e disabilitazione CDP su porte non fidate.
- **Downgrade:** Rimozione totale della compatibilità con protocolli legacy insicuri (es. SSL 3.0).

## 🔗 Collegamenti

- **Strumenti e Comandi:** [[sslstrip]] · [[ettercap]] · [[scapy]] · [[tshark]]
- **Concetti correlati:** [[sicurezza-protocolli-rete-dns-snmp-smtp-ftp]]
- **Playbook:** N/D
