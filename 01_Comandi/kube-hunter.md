---
tags: [tool, cybersec, network-scanning]
aliases: []
ports_protocols: [TCP, HTTPS/6443]
privileges: "user"
opsec_noise: "Rumoroso (scansione attiva di servizi e API Kubernetes)"
date: 2026-12-14
---

# 🛠️ kube-hunter

## 📖 Descrizione e Funzionamento

**kube-hunter** ([kube-hunter.aquasec.com](https://kube-hunter.aquasec.com/)) è un tool di ricognizione e penetration testing progettato per identificare debolezze di sicurezza e verificare l'esposizione dei servizi nei cluster **Kubernetes**, sia dall'esterno che dall'interno del cluster (pod).

## 💻 Sintassi Base / Avvio

```bash
N/D negli appunti
```

## 🚩 Opzioni, Flag e Moduli Principali

- `N/D negli appunti`

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Ricognizione e pentesting di un cluster Kubernetes

- **Obiettivo:** Individuare API server esposti, porte non protette o misconfigurazioni sfruttabili.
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

- **Privilegi e Requisiti:** Utente standard; richiede autorizzazione nello *scope*.
- **Limiti e Falsi Positivi:** Le modalità attive possono generare alert nei sistemi di monitoraggio runtime.

## 🛡️ Rilevamento e Difesa (Blue Team)

- Limitare l'accesso all'API server Kubernetes, applicare RBAC rigoroso e monitorare con `[[falco]]`.

## 🔗 Argomenti Correlati

- **Teoria:** [[sicurezza-virtualizzazione-container-e-kubernetes]]
- **Tool correlati:** [[kube-bench]] · [[falco]]
- **Playbook:** N/D
