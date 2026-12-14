---
tags: [tool, cybersec, network-scanning]
aliases: [Greenbone]
ports_protocols: [TCP, UDP]
privileges: "user | root/sudo"
opsec_noise: "Rumoroso (scanner di vulnerabilità infrastrutturale)"
date: 2026-12-14
---

# 🛠️ openvas

## 📖 Descrizione e Funzionamento

**OpenVAS** ([openvas.org](https://www.openvas.org)) è un'architettura open-source di **Vulnerability Assessment** gestita da Greenbone Networks. Permette di eseguire scansioni infrastrutturali tramite interfaccia web (`Scans -> Tasks`, `Task Wizard`, `Advanced Task Wizard`, `Configuration -> Schedules`) o tramite API programmabile ([docs.greenbone.net](https://docs.greenbone.net/#user_documentation)).

## 💻 Sintassi Base / Avvio

```bash
N/D negli appunti (gestito tramite interfaccia web Greenbone o API)
```

## 🚩 Opzioni, Flag e Moduli Principali

- `N/D negli appunti`

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Scansione vulnerabilità infrastrutturale

- **Obiettivo:** Individuare configurazioni errate, patch mancanti e vulnerabilità note (es. RCE) su host e reti.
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

- **Privilegi e Requisiti:** Richiede feed NVT aggiornati e autorizzazione nelle RoE.
- **Limiti e Falsi Positivi:** I risultati devono essere validati manualmente per eliminare falsi positivi.

## 🛡️ Rilevamento e Difesa (Blue Team)

- Utilizzare OpenVAS per audit periodici interni e validazione delle patch.

## 🔗 Argomenti Correlati

- **Teoria:** [[scansione-vulnerabilita-e-validazione]]
- **Tool correlati:** [[nmap]]
- **Playbook:** N/D
