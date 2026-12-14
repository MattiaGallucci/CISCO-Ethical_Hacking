---
tags: [theory, cybersec, wireless-rf]
aliases: [Rogue AP, Evil Twin, KRACK, WPA3, FragAttacks, KARMA, WPS, Bluejacking, Bluesnarfing, BLE, RFID]
standards: [802.11, 802.11w, WEP, WPA, WPA2, WPA3, OBEX]
ports_protocols: [802.11, Bluetooth, BLE, RFID]
date: 2026-12-13
---

# 🧠 Sicurezza Wireless (WEP/WPA/WPA3), Bluetooth e RFID

## 📖 Definizione e Principio di Funzionamento

Le reti wireless e le tecnologie a radiofrequenza (Wi-Fi 802.11, Bluetooth/BLE, RFID) espongono il perimetro fisico attraverso il mezzo radio, rendendo possibili intercettazioni passive, iniezioni di frame e attacchi di prossimità.

## ⚔️ Vettori di Attacco e Varianti

### 1. Rogue AP, Evil Twin, Deautenticazione e KARMA
- **Rogue AP & Evil Twin:** AP non autorizzati che replicano l'SSID aziendale, combinati con **DNS Spoofing** (`[[ettercap]]`) e **Captive Portal** malevoli per *credential harvesting*.
- **Deautenticazione / Disassociazione:** Iniezione di frame 802.11 contraffatti (`[[aireplay-ng]]`) per disconnettere client e forzarli su un Evil Twin o catturare l'handshake.
- **PNL e KARMA:** Intercettazione delle *probe request* emesse dai client per reti nella **Preferred Network List (PNL)** e creazione istantanea di un AP con lo stesso SSID.
- **Jamming & War Driving/Flying:** Disturbo radio (2.4/5 GHz) per DoS; mappatura geografica con droni e **WiGLE** ([wigle.net](https://wigle.net)).

### 2. WEP, WPA/WPA2, KRACK, WPA3 e WPS
- **WEP:** Chiavi 40/104 bit + **IV a 24 bit** in chiaro su **RC4** (*IV reuse*). Sfruttabile con *ARP request replay* (`[[aireplay-ng]]`) o attacchi di frammentazione per ottenere **1500 byte di PRGA** (`[[packetforge-ng]]`).
- **WPA/WPA2:** Vulnerabile alla cattura del **4-Way Handshake** e cracking offline (`[[aircrack-ng]]`), oltre agli attacchi **KRACK** ([krackattacks.com](https://www.krackattacks.com)) che forzano la reinstallazione delle chiavi azzerando i nonce.
- **WPA3:** Usa **Dragonfly Handshake (SAE)**, ma ha presentato vulnerabilità *side-channel*, *downgrade*, *DoS* ([wpa3.mathyvanhoef.com](https://wpa3.mathyvanhoef.com)) e **FragAttacks** ([fragattacks.com](https://www.fragattacks.com)) su frammentazione/aggregazione 802.11.
- **WPS PIN:** Brute-force online su PIN a 8 cifre (ridotto a 11.000 combinazioni) tramite `[[reaver]]`.

### 3. Bluetooth, BLE e RFID
- **Bluejacking vs Bluesnarfing:** Invio di **vCard** indesiderate via **OBEX** (*Bluejacking*) vs furto di dati e **IMEI** (`[[bluesnarfer]]`).
- **BLE:** Attacchi On-Path, DoS e *fingerprinting* IoT.
- **RFID (LF 120-140 kHz, HF 13.56 MHz, UHF 860-960 MHz):** Lettura silenziosa/clonazione (`[[proxmark3]]`), *skimming* e amplificazione NFC.

## 🛡️ Hardening, Mitigazione e Rilevamento

- Abilitare **802.11w (MFP)** contro la deautenticazione; disabilitare **WEP** e **WPS**; adottare **WPA3** con patch aggiornate; usare sistemi **WIPS** contro Rogue AP/Evil Twin e validazione rigorosa dei certificati lato client.

## 🔗 Collegamenti

- **Strumenti e Comandi:** [[airmon-ng]] · [[airodump-ng]] · [[aireplay-ng]] · [[aircrack-ng]] · [[packetforge-ng]] · [[reaver]] · [[ettercap]] · [[bluesnarfer]] · [[proxmark3]]
- **Concetti correlati:** [[sicurezza-fisica-e-controllo-accessi]] · [[attacchi-livello-2-3-dos-e-nac]]
- **Playbook:** [[cracking-wep-e-handshake-wpa2]]
