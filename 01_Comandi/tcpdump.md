---
tags: [tool, cybersec, network-scanning, web-appsec]
aliases: []
ports_protocols: [TCP, UDP, HTTP/80, IP]
privileges: "root/sudo"
opsec_noise: "Passivo (sniffing locale su interfaccia di rete)"
date: 2026-12-13
---

# 🛠️ tcpdump

## 📖 Descrizione e Funzionamento

**tcpdump** è uno sniffer di rete a riga di comando per catturare e analizzare pacchetti raw in transito su un'interfaccia. Viene utilizzato per validare l'handshake TCP a tre vie (`SYN`, `SYN-ACK`, `ACK`) e le successive transazioni applicative (es. `HTTP GET` e `200 OK`).

## 💻 Sintassi Base / Avvio

```bash
sudo tcpdump [opzioni] [filtro]
```

## 🚩 Opzioni, Flag e Moduli Principali

- `net <CIDR>` → **Filtro sottorete:** Cattura solo il traffico da/verso la rete specificata (es. `net 185.199.0.0/16`).
- `-v` / `-vv` → **Verbose:** Aumenta il livello di dettaglio della decodifica dei protocolli.

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Cattura dell'handshake TCP e transazione HTTP

- **Obiettivo:** Osservare l'instaurazione della connessione TCP e lo scambio HTTP `GET / HTTP/1.1` → `200 OK`.
- **Comando:**
  ```bash
  sudo tcpdump net 185.199.0.0/16
  ```
- **Output di esempio e lettura:**
  ```text
  192.168.78.6.37328 > 185.199.109.153.http: Flags [S], seq ...
  185.199.109.153.http > 192.168.78.6.37328: Flags [S.], seq ..., ack ...
  192.168.78.6.37328 > 185.199.109.153.http: Flags [.], ack 1
  192.168.78.6.37328 > 185.199.109.153.http: Flags [P.], length 78: HTTP: GET / HTTP/1.1
  185.199.109.153.http > 192.168.78.6.37328: Flags [P.], length 6403: HTTP: HTTP/1.1 200 OK
  ```
  > **Analisi:** `[S]` = SYN, `[S.]` = SYN-ACK, `[.]` = ACK, `[P.]` = PUSH+ACK con il payload HTTP.

## ⚠️ Note Operative, Limiti e Falsi Positivi

- **Privilegi e Requisiti:** Richiede `sudo` / `root` per catturare pacchetti raw sull'interfaccia.
- **Limiti e Falsi Positivi:** Su traffico cifrato (HTTPS/TLS) il payload applicativo non è leggibile in chiaro.

## 🛡️ Rilevamento e Difesa (Blue Team)

- Strumento difensivo passivo per analisi forense e diagnostica di rete; cifrare sempre il traffico applicativo con TLS/HTTPS.

## 🔗 Argomenti Correlati

- **Teoria:** [[protocollo-http-e-gestione-sessioni]]
- **Tool correlati:** [[tshark]] · [[scapy]]
- **Playbook:** N/D
