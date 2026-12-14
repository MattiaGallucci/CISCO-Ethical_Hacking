---
tags: [tool, cybersec, sistema-rete]
aliases: []
ports_protocols: []
privileges: "root/sudo (accesso alle syscall del kernel)"
opsec_noise: "Passivo (motore di threat detection runtime)"
date: 2026-12-14
---

# 🛠️ falco

## 📖 Descrizione e Funzionamento

**Falco** ([falco.org](https://falco.org/)) è un motore di *threat detection* e monitoraggio runtime per ambienti cloud-native e **Kubernetes**. Analizza le chiamate di sistema (*syscall*) per rilevare attività anomale o violazioni delle policy di sicurezza all'interno dei pod e dei nodi.

## 💻 Sintassi Base / Avvio

```bash
N/D negli appunti
```

## 🚩 Opzioni, Flag e Moduli Principali

- `N/D negli appunti`

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Monitoraggio runtime e rilevamento anomalie in Kubernetes

- **Obiettivo:** Rilevare in tempo reale tentativi di *container breakout*, esecuzione di shell nei pod o accessi a file sensibili.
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

- **Privilegi e Requisiti:** Richiede privilegi elevati sul nodo per intercettare le syscall del kernel.
- **Limiti e Falsi Positivi:** Richiede tuning delle regole per evitare falsi positivi su workload legittimi.

## 🛡️ Rilevamento e Difesa (Blue Team)

- Strumento difensivo chiave per il Blue Team in ambienti Kubernetes/cloud-native.

## 🔗 Argomenti Correlati

- **Teoria:** [[sicurezza-virtualizzazione-container-e-kubernetes]]
- **Tool correlati:** [[kube-bench]] · [[kube-hunter]] · [[clair]]
- **Playbook:** N/D
