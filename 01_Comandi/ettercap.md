---
tags: [tool, cybersec, network-scanning]
aliases: []
ports_protocols: [ARP, DNS/53, HTTP/80]
privileges: "root/sudo"
opsec_noise: "Rumoroso (ARP/DNS spoofing in rete locale)"
date: 2026-12-13
---

# 🛠️ ettercap

## 📖 Descrizione e Funzionamento

**Ettercap** è uno strumento per attacchi on-path (MITM) e **DNS spoofing**. In scenari di *credential harvesting* (es. combinati con Rogue AP / Evil Twin), intercetta le richieste DNS della vittima e la reindirizza silenziosamente verso un server locale controllato dall'attaccante che ospita una copia clone del sito legittimo.

## 💻 Sintassi Base / Avvio

```bash
N/D negli appunti
```

## 🚩 Opzioni, Flag e Moduli Principali

- `N/D negli appunti`

## 🚀 Utilizzi Pratici e Analisi Output

### 1. DNS Spoofing per Credential Harvesting

- **Obiettivo:** Reindirizzare un utente verso un portale clonato per acquisire le credenziali di login.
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

- **Privilegi e Requisiti:** Richiede `root`/`sudo` e posizionamento on-path.
- **Limiti e Falsi Positivi:** La presenza di HTTPS con certificati validi e HSTS genera avvisi critici nel browser della vittima.

## 🛡️ Rilevamento e Difesa (Blue Team)

- Implementare DAI (*Dynamic ARP Inspection*), DNSSEC e validazione rigorosa dei certificati TLS.

## 🔗 Argomenti Correlati

- **Teoria:** [[attacchi-livello-2-3-dos-e-nac]] · [[sicurezza-wireless-wep-wpa-e-rf]]
- **Tool correlati:** [[sslstrip]]
- **Playbook:** N/D
