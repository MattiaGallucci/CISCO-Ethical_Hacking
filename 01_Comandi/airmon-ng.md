---
tags: [tool, cybersec, wireless-rf]
aliases: []
ports_protocols: [802.11]
privileges: "root/sudo"
opsec_noise: "Passivo (configura l'interfaccia locale in monitor mode)"
date: 2026-12-13
---

# 🛠️ airmon-ng

## 📖 Descrizione e Funzionamento

**Airmon-ng** (parte della suite **Aircrack-ng**, [aircrack-ng.org](https://www.aircrack-ng.org)) gestisce le interfacce wireless Linux per abilitare la **monitor mode** (modalità monitoraggio), necessaria per catturare frame 802.11 a basso livello ed eseguire packet injection.

## 💻 Sintassi Base / Avvio

```bash
airmon-ng start <interfaccia> [canale]
```

## 🚩 Opzioni, Flag e Moduli Principali

- `start <interfaccia> [canale]` → **Abilita monitor mode:** Crea un'interfaccia virtuale in monitor mode (es. `wlan1mon`), opzionalmente fissata su un canale specifico (es. `11`).
- `check kill` → **Termina processi interferenti:** Identifica e chiude processi di sistema (es. NetworkManager) che potrebbero interferire con il monitoring.

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Attivazione monitor mode e verifica interfaccia

- **Obiettivo:** Abilitare la modalità monitoraggio su `wlan1` per lo sniffing Wi-Fi.
- **Comando:**
  ```bash
  airmon-ng check kill
  airmon-ng start wlan1
  ip -s -h -c link show wlan1
  ```
- **Output di esempio e lettura:**
  ```text
  (mac80211 monitor mode vif enabled for [phy1]wlan1 on [phy1]wlan1mon)
  ```
  > **Analisi:** Conferma la creazione dell'interfaccia `wlan1mon` in monitor mode.

## ⚠️ Note Operative, Limiti e Falsi Positivi

- **Privilegi e Requisiti:** Richiede `root`/`sudo` e un adattatore Wi-Fi con driver compatibili con monitor mode/packet injection.
- **Limiti e Falsi Positivi:** `check kill` interrompe la gestione di rete standard (NetworkManager).

## 🛡️ Rilevamento e Difesa (Blue Team)

- La messa in monitor mode è locale e passiva, non rilevabile direttamente via radio.

## 🔗 Argomenti Correlati

- **Teoria:** [[sicurezza-wireless-wep-wpa-e-rf]]
- **Tool correlati:** [[airodump-ng]] · [[aireplay-ng]] · [[aircrack-ng]]
- **Playbook:** [[cracking-wep-e-handshake-wpa2]]
