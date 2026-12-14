---
tags: [tool, cybersec, wireless-rf]
aliases: []
ports_protocols: [BLE]
privileges: "root/sudo"
opsec_noise: "Rumoroso (intercettazione, hooking e manipolazione pacchetti BLE)"
date: 2026-12-14
---

# 🛠️ btlejuice

## 📖 Descrizione e Funzionamento

**BtleJuice** ([github.com/DigitalSecurity/BtleJuice](https://github.com/DigitalSecurity/BtleJuice)) è un framework completo per eseguire attacchi **On-Path (MITM)**, hooking e manipolazione dei pacchetti su dispositivi **Bluetooth Low Energy (BLE)**.

## 💻 Sintassi Base / Avvio

```bash
N/D negli appunti
```

## 🚩 Opzioni, Flag e Moduli Principali

- `N/D negli appunti`

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Hooking e manipolazione del traffico BLE

- **Obiettivo:** Intercettare e modificare in tempo reale i messaggi BLE scambiati tra client e dispositivo IoT.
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

- **Privilegi e Requisiti:** Richiede interfacce BLE dedicate e privilegi `root`/`sudo`.
- **Limiti e Falsi Positivi:** N/D

## 🛡️ Rilevamento e Difesa (Blue Team)

- Implementare cifratura applicativa AES e autenticazione reciproca tra app e dispositivo BLE.

## 🔗 Argomenti Correlati

- **Teoria:** [[sicurezza-iot-ics-scada-e-ipmi]]
- **Tool correlati:** [[gattacker]]
- **Playbook:** N/D
