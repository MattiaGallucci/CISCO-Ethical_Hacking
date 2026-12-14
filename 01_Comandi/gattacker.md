---
tags: [tool, cybersec, wireless-rf]
aliases: []
ports_protocols: [BLE, GATT]
privileges: "root/sudo"
opsec_noise: "Rumoroso (esegue attacchi MITM su profili GATT BLE)"
date: 2026-12-14
---

# 🛠️ gattacker

## 📖 Descrizione e Funzionamento

**GATTacker** ([github.com/securing/gattacker](https://github.com/securing/gattacker)) è uno strumento specializzato nell'intercettazione e nell'esecuzione di attacchi **On-Path (Man-in-the-Middle)** su profili **GATT** (*Generic Attribute Profile*) del protocollo **Bluetooth Low Energy (BLE)**.

## 💻 Sintassi Base / Avvio

```bash
N/D negli appunti
```

## 🚩 Opzioni, Flag e Moduli Principali

- `N/D negli appunti`

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Intercettazione e MITM su dispositivi BLE

- **Obiettivo:** Clonare gli *advertisement* BLE di un dispositivo legittimo e intercettare/manipolare i dati in transito.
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

- **Privilegi e Requisiti:** Richiede hardware Bluetooth LE compatibile e privilegi `root`/`sudo`.
- **Limiti e Falsi Positivi:** Efficace quando i produttori non abilitano la cifratura AES a livello applicativo.

## 🛡️ Rilevamento e Difesa (Blue Team)

- Abilitare la cifratura AES end-to-end a livello applicativo oltre al pairing BLE standard.

## 🔗 Argomenti Correlati

- **Teoria:** [[sicurezza-iot-ics-scada-e-ipmi]]
- **Tool correlati:** [[btlejuice]]
- **Playbook:** N/D
