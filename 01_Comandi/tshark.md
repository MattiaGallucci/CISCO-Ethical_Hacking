---
tags: [tool, cybersec, network-scanning]
aliases: []
ports_protocols: [TCP, UDP, ICMP, IP]
privileges: "root/sudo"
opsec_noise: "Passivo (ascolto/cattura traffico su interfaccia)"
date: 2026-12-13
---

# 🛠️ tshark

## 📖 Descrizione e Funzionamento

**tshark** è l'analizzatore di traffico a riga di comando di Wireshark. Permette di catturare e ispezionare in tempo reale i pacchetti in transito su un'interfaccia di rete, risultando utile sia per verificare l'effettivo invio di pacchetti forgiati (es. con `[[scapy]]`) sia per l'analisi difensiva.

## 💻 Sintassi Base / Avvio

```bash
sudo tshark [filtro]
```

## 🚩 Opzioni, Flag e Moduli Principali

- `host <IP>` → **Filtro host:** Cattura esclusivamente i pacchetti da/verso l'indirizzo IP specificato.

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Monitoraggio di pacchetti ICMP e TCP in tempo reale

- **Obiettivo:** Verificare la ricezione di pacchetti ICMP o TCP SYN e le relative risposte (`SYN, ACK` / `RST`).
- **Comando:**
  ```bash
  sudo tshark host 192.168.78.142
  ```
- **Output di esempio e lettura:**
  ```text
  1 0.000000000 192.168.78.142 -> 192.168.88.251 TCP 60 20 -> 445 [SYN] Seq=0 Win=8192 Len=0
  2 0.000033735 192.168.88.251 -> 192.168.78.142 TCP 58 445 -> 20 [SYN, ACK] Seq=0 Ack=1 Win=64240 Len=0 MSS=1460
  3 0.001065273 192.168.78.142 -> 192.168.88.251 TCP 60 20 -> 445 [RST] Seq=1 Win=0 Len=0
  ```
  > **Analisi:** Conferma l'handshake incompleto (`SYN` -> `SYN, ACK` -> `RST`) tipico di una scansione semiaperta.

## ⚠️ Note Operative, Limiti e Falsi Positivi

- **Privilegi e Requisiti:** Richiede `sudo` / `root` per catturare pacchetti sulle interfacce di rete.
- **Limiti e Falsi Positivi:** Su reti ad alto traffico è necessario applicare filtri precisi per non saturare l'output.

## 🛡️ Rilevamento e Difesa (Blue Team)

- Strumento difensivo d'elezione per il Blue Team per ispezionare anomalie di traffico, tentativi di port scanning o payload sospetti.

## 🔗 Argomenti Correlati

- **Teoria:** [[ricognizione-attiva-e-passiva]] · [[enumerazione-e-scansione-porte]]
- **Tool correlati:** [[scapy]] · [[nmap]]
- **Playbook:** N/D
