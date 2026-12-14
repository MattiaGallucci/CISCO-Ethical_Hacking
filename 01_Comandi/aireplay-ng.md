---
tags: [tool, cybersec, wireless-rf]
aliases: []
ports_protocols: [802.11]
privileges: "root/sudo"
opsec_noise: "Rumoroso (inietta frame di deautenticazione o ARP replay via radio)"
date: 2026-12-13
---

# 🛠️ aireplay-ng

## 📖 Descrizione e Funzionamento

**Aireplay-ng** (suite Aircrack-ng) è uno strumento per l'iniezione di frame 802.11. Viene utilizzato per due scopi principali: eseguire **attacchi di deautenticazione** (forzare la disconnessione dei client per catturare il 4-Way Handshake o dirottarli su un Evil Twin) ed eseguire **ARP request replay** per generare rapidamente nuovi IV contro reti WEP.

## 💻 Sintassi Base / Avvio

```bash
aireplay-ng <modalità> [opzioni] <interfaccia_monitor>
```

## 🚩 Opzioni, Flag e Moduli Principali

- `-3` → **ARP Request Replay:** Intercetta richieste ARP legittime e le reinietta continuamente per forzare la generazione di nuovi IV WEP.
- `-b <BSSID>` → **AP Target:** Indirizzo MAC dell'Access Point.
- `-h <SMAC>` → **Source MAC:** Indirizzo MAC sorgente (spoofato).
- `-c <DMAC>` → **Client Target:** Indirizzo MAC della vittima da deautenticare.

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Iniezione ARP Replay (WEP)

- **Obiettivo:** Accelerare la raccolta di IV su una rete WEP.
- **Comando:**
  ```bash
  aireplay-ng -3 -b 08:02:8E:D3:88:82 -h 00:0F:B5:88:AC:82 wlan0
  ```
- **Output di esempio e lettura:**
  ```text
  # Inietta pacchetti ARP incrementando rapidamente il contatore #Data in airodump-ng.
  ```
  > **Analisi:** Quando `#Data` / IV raggiunge decine di migliaia di pacchetti, `[[aircrack-ng]]` può ricavare la chiave WEP.

## ⚠️ Note Operative, Limiti e Falsi Positivi

- **Privilegi e Requisiti:** Richiede `root`/`sudo` e scheda Wi-Fi che supporti la *packet injection*.
- **Limiti e Falsi Positivi:** La deautenticazione è bloccata dallo standard **802.11w (MFP)**.

## 🛡️ Rilevamento e Difesa (Blue Team)

- Abilitare **802.11w (Management Frame Protection)** e utilizzare sistemi **WIPS** per rilevare flood di frame deauth.

## 🔗 Argomenti Correlati

- **Teoria:** [[sicurezza-wireless-wep-wpa-e-rf]]
- **Tool correlati:** [[airmon-ng]] · [[airodump-ng]] · [[aircrack-ng]] · [[packetforge-ng]]
- **Playbook:** [[cracking-wep-e-handshake-wpa2]]
