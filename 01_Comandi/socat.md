---
tags: [tool, cybersec, post-exploitation]
aliases: []
ports_protocols: [TCP, UDP]
privileges: "user | root/sudo"
opsec_noise: "Medio (relay di rete per reverse shell)"
date: 2026-12-14
---

# 🛠️ socat

## 📖 Descrizione e Funzionamento

**socat** ([dest-unreach.org/socat](http://www.dest-unreach.org/socat)) è un'utility di rete avanzata utilizzata in fase di post-sfruttamento come **relay** per instradare ed erogare molteplici *reverse shell* simultanee verso l'infrastruttura C2.

## 💻 Sintassi Base / Avvio

```bash
N/D negli appunti
```

## 🚩 Opzioni, Flag e Moduli Principali

- `N/D negli appunti`

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Relay per reverse shell multiple

- **Obiettivo:** Instradare connessioni di post-sfruttamento tra target e server C2.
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

- **Privilegi e Requisiti:** Utente standard (o `sudo` per porte < 1024).
- **Limiti e Falsi Positivi:** N/D

## 🛡️ Rilevamento e Difesa (Blue Team)

- Monitorare processi `socat` non autorizzati e connessioni in uscita anomale.

## 🔗 Argomenti Correlati

- **Teoria:** [[infrastrutture-c2-e-living-off-the-land]]
- **Tool correlati:** [[nc]] · [[trevorc2]] · [[dnscat2]]
- **Playbook:** N/D
