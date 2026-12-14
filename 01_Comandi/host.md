---
tags: [tool, cybersec, ricognizione-osint]
aliases: []
ports_protocols: [DNS/53]
privileges: "user"
opsec_noise: "Passivo (interrogazione DNS standard)"
date: 2026-12-13
---

# 🛠️ host

## 📖 Descrizione e Funzionamento

**host** è un'utility nativa a riga di comando Linux per eseguire risoluzioni DNS rapide. Restituisce in formato sintetico gli indirizzi IPv4, IPv6 e i server di posta (MX) associati a un dominio.

## 💻 Sintassi Base / Avvio

```bash
host <dominio>
```

## 🚩 Opzioni, Flag e Moduli Principali

- `<dominio>` → **Target:** Nome di dominio da risolvere.

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Risoluzione rapida IPv4, IPv6 e MX di un dominio

- **Obiettivo:** Ottenere rapidamente gli indirizzi IP e i mail server di un dominio per verificare se è ospitato su infrastruttura proprietaria o cloud.
- **Comando:**
  ```bash
  host example.com
  ```
- **Output di esempio e lettura:**
  ```text
  example.com has address 3.230.129.93
  example.com has address 52.3.144.142
  example.com has IPv6 address 2600:1f18:631e:2f80:77e5:13a7:6533:7584
  example.com mail is handled by 1 aspmx.l.google.com.
  ```
  > **Analisi:** Gli indirizzi IPv4 estratti possono essere successivamente verificati con `[[whois]]` per identificare il provider cloud (es. AWS).

## ⚠️ Note Operative, Limiti e Falsi Positivi

- **Privilegi e Requisiti:** Utente standard.
- **Limiti e Falsi Positivi:** Output sintetico rispetto a `[[dig]]`; non mostra dettagli su DNSSEC o TTL.

## 🛡️ Rilevamento e Difesa (Blue Team)

- Implementare *Split-Horizon DNS* e monitorare eventuali enumerazioni massive.

## 🔗 Argomenti Correlati

- **Teoria:** [[ricognizione-attiva-e-passiva]]
- **Tool correlati:** [[dig]] · [[dnsrecon]] · [[whois]]
- **Playbook:** [[ricognizione-passiva-osint-dominio]]
