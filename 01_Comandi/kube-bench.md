---
tags: [tool, cybersec, governance-compliance]
aliases: []
ports_protocols: []
privileges: "root/sudo (accesso ai file di configurazione del nodo Kubernetes)"
opsec_noise: "Passivo (audit locale di configurazione)"
date: 2026-12-14
---

# 🛠️ kube-bench

## 📖 Descrizione e Funzionamento

**kube-bench** ([github.com/aquasecurity/kube-bench](https://github.com/aquasecurity/kube-bench)) è uno strumento automatizzato che esegue verifiche di sicurezza sui cluster **Kubernetes** per accertarne la conformità rispetto ai requisiti dei **CIS Kubernetes Benchmarks**.

## 💻 Sintassi Base / Avvio

```bash
N/D negli appunti
```

## 🚩 Opzioni, Flag e Moduli Principali

- `N/D negli appunti`

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Audit di conformità CIS su cluster Kubernetes

- **Obiettivo:** Verificare l'hardening di nodi master, worker e componenti Kubernetes.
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

- **Privilegi e Requisiti:** Richiede accesso ai nodi del cluster Kubernetes per ispezionare i file di configurazione.
- **Limiti e Falsi Positivi:** Verifica la configurazione statica, non le vulnerabilità runtime.

## 🛡️ Rilevamento e Difesa (Blue Team)

- Eseguire periodicamente `kube-bench` per mantenere la conformità ai CIS Benchmarks.

## 🔗 Argomenti Correlati

- **Teoria:** [[sicurezza-virtualizzazione-container-e-kubernetes]]
- **Tool correlati:** [[kube-hunter]] · [[falco]]
- **Playbook:** N/D
