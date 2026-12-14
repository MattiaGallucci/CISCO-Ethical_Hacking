---
tags: [tool, cybersec, network-scanning]
aliases: []
ports_protocols: [SOCKS4, SOCKS5, HTTP, HTTPS]
privileges: "user"
opsec_noise: "Basso (instrada il traffico TCP attraverso Tor o catene di proxy)"
date: 2026-12-14
---

# 🛠️ proxychains

## 📖 Descrizione e Funzionamento

**Proxychains** ([github.com/haad/proxychains](https://github.com/haad/proxychains)) è un'utility che intercetta le chiamate di rete forzando qualsiasi connessione TCP generata da un'applicazione a transitare attraverso la rete **Tor** o una catena di server proxy esterni (**SOCKS4**, **SOCKS5**, **HTTP**, **HTTPS**), eludendo restrizioni IP dirette.

## 💻 Sintassi Base / Avvio

```bash
proxychains <comando>
```

## 🚩 Opzioni, Flag e Moduli Principali

- `<comando>` → **Applicazione:** Esegue il tool specificato instradandone il traffico TCP attraverso i proxy configurati.

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Instradamento di uno strumento attraverso Tor/Proxy

- **Obiettivo:** Mascherare l'IP sorgente o effettuare pivoting attraverso un proxy SOCKS.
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

- **Privilegi e Requisiti:** Utente standard; richiede servizio Tor o proxy attivo.
- **Limiti e Falsi Positivi:** Supporta solo connessioni TCP (non UDP/ICMP come `nmap -sU` o `ping`).

## 🛡️ Rilevamento e Difesa (Blue Team)

- Bloccare gli IP degli Exit Node di Tor tramite le liste dinamiche ufficiali.

## 🔗 Argomenti Correlati

- **Teoria:** [[tor-proxychains-e-dns-tunneling]]
- **Tool correlati:** [[nmap]]
- **Playbook:** N/D
