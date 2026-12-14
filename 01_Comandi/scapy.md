---
tags: [tool, cybersec, network-scanning]
aliases: []
ports_protocols: [IP, ICMP, TCP, UDP, DNS]
privileges: "root/sudo"
opsec_noise: "Variabile (dipende dai pacchetti forgiati e iniettati)"
date: 2026-12-13
---

# 🛠️ scapy

## 📖 Descrizione e Funzionamento

**Scapy** è un framework interattivo basato su Python per il *packet crafting*: permette di forgiare, iniettare, decodificare e intercettare pacchetti di rete a basso livello. I livelli della pila protocollare vengono combinati tramite l'operatore `/`.

## 💻 Sintassi Base / Avvio

```bash
sudo scapy
```

## 🚩 Opzioni, Flag e Moduli Principali

- `ls()` → **Elenco protocolli:** Mostra tutti i protocolli e formati strutturati supportati.
- `ls(<Protocollo>)` → **Campi protocollo:** Mostra i campi modificabili di un protocollo (es. `ls(TCP)`, `ls(DNS)`).
- `explore([filtro])` → **Esplorazione gerarchia:** Naviga i livelli e i tipi di pacchetto (es. `explore("dns")`).
- `send(<pacchetto>)` → **Invio Layer 3:** Invia pacchetti senza attendere risposta (es. `send(IP(dst="...")/ICMP()/"payload")`).
- `sr(<pacchetto>)` → **Send & Receive:** Invia pacchetti e cattura le risposte in `(ans, unans)` (es. scansione TCP SYN).

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Invio di pacchetto ICMP personalizzato e scansione TCP SYN

- **Obiettivo:** Iniettare un payload arbitrario in un pacchetto ICMP oppure eseguire una scansione TCP SYN sulla porta 445.
- **Comando:**
  ```python
  send(IP(dst="192.168.88.251")/ICMP()/"malicious_payload")
  ans, unans = sr(IP(dst='192.168.88.251')/TCP(dport=445,flags='S'))
  ```
- **Output di esempio e lettura:**
  ```text
  Begin emission:
  Finished sending 1 packets.
  ....*
  Received 5 packets, got 1 answers, remaining 0 packets
  ```
  > **Analisi:** Una risposta con flag `SA` (SYN-ACK) indica porta aperta; `RA` (RST-ACK) indica porta chiusa.

## ⚠️ Note Operative, Limiti e Falsi Positivi

- **Privilegi e Requisiti:** Richiede tassativamente `sudo` / `root` per manipolare raw socket e intestazioni di rete.
- **Limiti e Falsi Positivi:** N/D

## 🛡️ Rilevamento e Difesa (Blue Team)

- Monitorare il traffico con analizzatori come `[[tshark]]` e configurare IDS/IPS per rilevare payload anomali o flag TCP non standard.

## 🔗 Argomenti Correlati

- **Teoria:** [[ricognizione-attiva-e-passiva]] · [[enumerazione-e-scansione-porte]]
- **Tool correlati:** [[tshark]] · [[nmap]]
- **Playbook:** N/D
