---
tags: [tool, cybersec, wireless-rf]
aliases: []
ports_protocols: [802.11]
privileges: "root/sudo"
opsec_noise: "Passivo (ascolto/cattura frame 802.11 su interfaccia in monitor mode)"
date: 2026-12-13
---

# 🛠️ airodump-ng

## 📖 Descrizione e Funzionamento

**Airodump-ng** (suite Aircrack-ng) è uno sniffer wireless per catturare pacchetti 802.11 grezzi, mappare gli SSID/BSSID attivi, identificare i canali, i client associati e i protocolli di cifratura (WEP, WPA, WPA2, WPA3, OPN). È fondamentale per catturare gli **IV** (WEP) e il **4-Way Handshake** (WPA/WPA2).

## 💻 Sintassi Base / Avvio

```bash
airodump-ng <interfaccia_monitor>
```

## 🚩 Opzioni, Flag e Moduli Principali

- `-c <canale>` → **Canale:** Fissa la cattura su un canale specifico (es. `-c 11`).
- `--bssid <MAC>` → **Filtro AP:** Filtra il traffico per il BSSID dell'Access Point target.
- `-w <prefisso>` → **Scrittura file:** Salva i pacchetti catturati in file `.cap` con il prefisso indicato.

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Scansione globale e cattura mirata su BSSID

- **Obiettivo:** Individuare l'AP target e salvare il traffico/handshake in un file `.cap`.
- **Comando:**
  ```bash
  airodump-ng wlan1mon
  airodump-ng -c 11 --bssid 08:02:8E:D3:88:82 -w capture wlan0
  ```
- **Output di esempio e lettura:**
  ```text
  BSSID              PWR  Beacons  #Data  CH  ENC  CIPHER  AUTH  ESSID
  06:FD:57:76:39:AE  -28  30       0      11  WPA  TKIP    PSK   FREE-INTERNET
  ```
  > **Analisi:** Mostra `BSSID`, potenza segnale (`PWR`), canale (`CH`), cifratura (`ENC`/`CIPHER`/`AUTH`) e `ESSID` (anche per *hidden SSID* quando un client si associa).

## ⚠️ Note Operative, Limiti e Falsi Positivi

- **Privilegi e Requisiti:** Richiede `root`/`sudo` e interfaccia in monitor mode (`[[airmon-ng]]`).
- **Limiti e Falsi Positivi:** Senza `-c`, il *channel hopping* può far perdere pacchetti dell'handshake.

## 🛡️ Rilevamento e Difesa (Blue Team)

- Lo sniffing passivo non è rilevabile; proteggere le reti con WPA3 (SAE) e disabilitare WEP.

## 🔗 Argomenti Correlati

- **Teoria:** [[sicurezza-wireless-wep-wpa-e-rf]]
- **Tool correlati:** [[airmon-ng]] · [[aireplay-ng]] · [[aircrack-ng]]
- **Playbook:** [[cracking-wep-e-handshake-wpa2]]
