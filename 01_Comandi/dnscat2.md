---
tags: [tool, cybersec, post-exploitation]
aliases: []
ports_protocols: [DNS/53]
privileges: "user | root/sudo (per server DNS porta 53)"
opsec_noise: "Basso/Furtivo (incapsula traffico cifrato in query DNS TXT/MX)"
date: 2026-12-14
---

# 🛠️ dnscat2

## 📖 Descrizione e Funzionamento

**DNSCat2** ([github.com/iagox86/dnscat2](https://github.com/iagox86/dnscat2)) è un tool C2 (*Command and Control*) basato interamente sul protocollo **DNS**. Sfrutta le query di tipo `TXT` o `MX` per incapsulare traffico cifrato, eludendo i firewall perimetrali che non ispezionano le risoluzioni dei nomi.

## 💻 Sintassi Base / Avvio

```bash
N/D negli appunti
```

## 🚩 Opzioni, Flag e Moduli Principali

- `N/D negli appunti`

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Tunneling C2 cifrato su protocollo DNS

- **Obiettivo:** Stabilire un canale nascosto (*covert channel*) attraverso firewall restrittivi.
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

- **Privilegi e Requisiti:** Richiede un dominio autorevole controllato dall'attaccante.
- **Limiti e Falsi Positivi:** L'analisi DNS avanzata può rilevare sottodomini lunghi/entropici e volumi anomali di query `TXT`/`MX`.

## 🛡️ Rilevamento e Difesa (Blue Team)

- Implementare DNS inspection/RPZ per rilevare tunneling DNS e query `TXT`/`MX` anomale.

## 🔗 Argomenti Correlati

- **Teoria:** [[infrastrutture-c2-e-living-off-the-land]]
- **Tool correlati:** [[trevorc2]] · [[socat]]
- **Playbook:** N/D
