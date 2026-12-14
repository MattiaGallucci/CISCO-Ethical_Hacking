---
tags: [tool, cybersec, wireless-rf]
aliases: []
ports_protocols: [802.11, ARP, UDP, ICMP]
privileges: "user"
opsec_noise: "Passivo (genera pacchetti offline in file .pcap)"
date: 2026-12-13
---

# 🛠️ packetforge-ng

## 📖 Descrizione e Funzionamento

**Packetforge-ng** (suite Aircrack-ng) è un'utility per forgiare pacchetti wireless personalizzati (ARP, UDP, ICMP, null, custom) cifrati utilizzando un file **PRGA** (*Pseudo-Random Generation Algorithm*, 1500 byte) ottenuto tramite attacchi di frammentazione contro reti **WEP**. I pacchetti generati in formato `.pcap` vengono poi iniettati con `[[aireplay-ng]]`.

## 💻 Sintassi Base / Avvio

```bash
packetforge-ng <mode> <options>
```

## 🚩 Opzioni, Flag e Moduli Principali

- `--arp` (`-0`), `--udp` (`-1`), `--icmp` (`-2`), `--null` (`-3`), `--custom` (`-9`) → **Modalità pacchetto.**
- `-a <bssid>` / `-c <dmac>` / `-h <smac>` → **Indirizzi MAC** di AP, destinazione e sorgente.
- `-k <ip[:port]>` / `-l <ip[:port]>` → **IP/Porta** di destinazione e sorgente.
- `-y <file>` → **PRGA:** Legge il keystream PRGA dal file specificato.
- `-w <file>` → **Output:** Scrive il pacchetto forgiato nel file `.pcap`.
- `-e` → **Disabilita WEP:** Crea pacchetti non cifrati.

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Visualizzazione opzioni di forgiatura

- **Obiettivo:** Verificare modalità e parametri per creare un pacchetto ARP da iniettare.
- **Comando:**
  ```bash
  packetforge-ng --help
  ```
- **Output di esempio e lettura:**
  ```text
  Usage: packetforge-ng <mode> <options>
  Modes: --arp (-0), --udp (-1), --icmp (-2), --null (-3), --custom (-9)
  ```
  > **Analisi:** Selezionare la modalità e fornire il file PRGA con `-y`.

## ⚠️ Note Operative, Limiti e Falsi Positivi

- **Privilegi e Requisiti:** Richiede un file PRGA valido ottenuto da un attacco di frammentazione WEP.
- **Limiti e Falsi Positivi:** Applicabile solo a reti WEP legacy.

## 🛡️ Rilevamento e Difesa (Blue Team)

- Dismettere WEP e migrare a WPA2/WPA3.

## 🔗 Argomenti Correlati

- **Teoria:** [[sicurezza-wireless-wep-wpa-e-rf]]
- **Tool correlati:** [[aireplay-ng]] · [[aircrack-ng]]
- **Playbook:** N/D
