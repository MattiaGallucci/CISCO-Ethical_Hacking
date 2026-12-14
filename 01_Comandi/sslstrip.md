---
tags: [tool, cybersec, network-scanning]
aliases: []
ports_protocols: [HTTP/80, HTTPS/443]
privileges: "root/sudo"
opsec_noise: "Medio (intercetta e riscrive traffico HTTP/HTTPS in tempo reale)"
date: 2026-12-13
---

# 🛠️ sslstrip

## 📖 Descrizione e Funzionamento

**SSLStrip** ([github.com/moxie0/sslstrip](https://github.com/moxie0/sslstrip)), creato da Moxie Marlinspike, è uno strumento per attacchi on-path (MITM) a Livello 3/7. Analizza il traffico HTTPS in modo trasparente e dirotta le connessioni sicure restituendo alla vittima link HTTP non crittografati, permettendo di leggere in chiaro credenziali e dati sensibili.

## 💻 Sintassi Base / Avvio

```bash
N/D negli appunti
```

## 🚩 Opzioni, Flag e Moduli Principali

- `N/D negli appunti`

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Downgrade trasparente HTTPS → HTTP in scenario MITM

- **Obiettivo:** Intercettare credenziali in chiaro degradando le connessioni HTTPS verso HTTP.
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

- **Privilegi e Requisiti:** Richiede una posizione on-path (es. tramite ARP poisoning) per intercettare il traffico.
- **Limiti e Falsi Positivi:** Mitigato da **HSTS** (*HTTP Strict Transport Security*) sui browser e siti moderni.

## 🛡️ Rilevamento e Difesa (Blue Team)

- Implementare HSTS (con preload), proteggere la rete L2 da ARP poisoning (DAI) e disabilitare protocolli legacy.

## 🔗 Argomenti Correlati

- **Teoria:** [[attacchi-livello-2-3-dos-e-nac]]
- **Tool correlati:** [[ettercap]]
- **Playbook:** N/D
