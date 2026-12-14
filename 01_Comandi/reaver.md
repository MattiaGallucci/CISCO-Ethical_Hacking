---
tags: [tool, cybersec, wireless-rf]
aliases: []
ports_protocols: [802.11, WPS]
privileges: "root/sudo"
opsec_noise: "Rumoroso (attacco brute-force online contro il PIN WPS dell'AP)"
date: 2026-12-13
---

# 🛠️ reaver

## 📖 Descrizione e Funzionamento

**Reaver** ([github.com/t6x/reaver-wps-fork-t6x](https://github.com/t6x/reaver-wps-fork-t6x)) automatizza gli attacchi di forza bruta online contro il **PIN a 8 cifre di Wi-Fi Protected Setup (WPS)** per recuperare la chiave **WPA/WPA2-PSK** dell'access point. Sfrutta il fatto che WPS convalida separatamente le prime 4 cifre e le successive 3 (l'ottava è un checksum), riducendo lo spazio di ricerca a sole **11.000 combinazioni**.

## 💻 Sintassi Base / Avvio

```bash
N/D negli appunti
```

## 🚩 Opzioni, Flag e Moduli Principali

- `N/D negli appunti`

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Brute-force del PIN WPS per recupero WPA-PSK

- **Obiettivo:** Recuperare la chiave WPA/WPA2-PSK interrogando sequenzialmente i PIN WPS.
- **Comando:**
  ```bash
  N/D negli appunti
  ```
- **Output di esempio e lettura:**
  ```text
  N/D negli appunti
  ```
  > **Analisi:** N/D negli appunti

## ⚠️ Note Operative, Limiti e Falsi Positivi

- **Privilegi e Requisiti:** Richiede `root`/`sudo` e scheda Wi-Fi in monitor mode con supporto packet injection.
- **Limiti e Falsi Positivi:** I firmware moderni implementano *rate-limiting* o blocco temporaneo del WPS dopo tentativi falliti.

## 🛡️ Rilevamento e Difesa (Blue Team)

- Disabilitare completamente **WPS** sugli Access Point aziendali e domestici.

## 🔗 Argomenti Correlati

- **Teoria:** [[sicurezza-wireless-wep-wpa-e-rf]]
- **Tool correlati:** [[airmon-ng]] · [[airodump-ng]]
- **Playbook:** N/D
