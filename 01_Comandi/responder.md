---
tags: [tool, cybersec, windows-ad]
aliases: []
ports_protocols: [LLMNR/5355, NBT-NS/137, SMB/445]
privileges: "root/sudo"
opsec_noise: "Rumoroso (risponde a query broadcast/multicast in rete locale)"
date: 2026-12-13
---

# 🛠️ responder

## 📖 Descrizione e Funzionamento

**Responder** è lo strumento di riferimento per l'avvelenamento dei protocolli di risoluzione dei nomi locali **LLMNR** (UDP 5355) e **NBT-NS** (UDP 137) in reti Windows. Simula di essere la fonte autorevole per query non risolte dal DNS, inducendo la vittima ad autenticarsi verso l'attaccante e catturando username e **hash NTLMv2** per il cracking offline.

## 💻 Sintassi Base / Avvio

```bash
N/D negli appunti
```

## 🚩 Opzioni, Flag e Moduli Principali

- `N/D negli appunti`

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Avvelenamento LLMNR/NBT-NS e cattura hash NTLMv2

- **Obiettivo:** Intercettare richieste di risoluzione nomi locali e catturare gli hash NTLMv2 delle vittime.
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

- **Privilegi e Requisiti:** Richiede `root`/`sudo` e accesso diretto alla sottorete locale (L2).
- **Limiti e Falsi Positivi:** Inefficace se LLMNR e NetBIOS sono disabilitati tramite GPO (`EnableMulticast = 0`).

## 🛡️ Rilevamento e Difesa (Blue Team)

- Disabilitare LLMNR (`HKLM\Software\Policies\Microsoft\Windows NT\DNSClient\EnableMulticast = 0`) e NetBIOS over TCP/IP tramite GPO.
- Monitorare risposte LLMNR/NBT-NS non autorizzate in rete locale.

## 🔗 Argomenti Correlati

- **Teoria:** [[avvelenamento-llmnr-nbt-ns-e-smb]]
- **Tool correlati:** [[msfconsole]] · [[mimikatz]]
- **Playbook:** N/D
