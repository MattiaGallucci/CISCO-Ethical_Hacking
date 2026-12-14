---
tags: [theory, cybersec, network-scanning, post-exploitation]
aliases: [Tor, Onion Routing, DNS Tunneling, Encrypted Traffic Analytics]
standards: [DNS, SOCKS4, SOCKS5]
ports_protocols: [DNS/53, TCP]
date: 2026-12-14
---

# 🧠 Tor, Proxychains e DNS Tunneling

## 📖 Definizione e Principio di Funzionamento

Tecniche di anonimizzazione, instradamento del traffico ed esfiltrazione dati attraverso canali cifrati o protocolli di servizio non tradizionali.

## ⚙️ Anatomia Tecnica e Meccanismo

### 1. Rete Tor (Onion Routing) e Proxychains
- **Onion Routing:** Il client cifra i dati a strati; ogni relè decifra solo il proprio strato per inoltrare al nodo successivo, fino all'**Exit Node** che invia il traffico in chiaro a destinazione.
- `[[proxychains]]`: Forza applicazioni TCP a transitare su Tor o proxy SOCKS4/SOCKS5/HTTP/HTTPS.

### 2. Crittografia Duale e Ispezione del Traffico
La crittografia end-to-end (E2EE) ostacola le indagini forensi; i moderni NGFW/NGIPS eseguono ispezione TLS (decifratura/ricifratura), mentre architetture come **Cisco Encrypted Traffic Analytics (ETA)**, **NetFlow** e **passive DNS (pDNS)** rilevano anomalie statistiche senza decifrare il payload.

### 3. DNS Tunneling (Esfiltrazione DNS)
Codifica dati arbitrari nei sottodomini delle query DNS (Base64, Base32, Hex, binario 8-bit, NetBIOS) verso un nameserver controllato dall'attaccante. Strumenti principali: `[[dnscat2]]`, **DeNiSe**, **dns2tcp**, **DNScapy**, **Heyoka**, **iodine** (interfaccia TUN/TAP), **sods**, **psudp** e malware come **Feederbot/Moto**.

## 🛡️ Hardening, Mitigazione e Rilevamento

- Bloccare gli IP degli Exit Node di Tor tramite liste dinamiche ufficiali; implementare ispezione DNS per rilevare tunneling; correlare metadati NetFlow e pDNS.

## 🔗 Collegamenti

- **Strumenti e Comandi:** [[proxychains]] · [[dnscat2]] · [[scapy]]
- **Concetti correlati:** [[infrastrutture-c2-e-living-off-the-land]]
- **Playbook:** N/D
