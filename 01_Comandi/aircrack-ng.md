---
tags: [tool, cybersec, wireless-rf]
aliases: []
ports_protocols: [802.11]
privileges: "user"
opsec_noise: "Passivo (cracking offline su file .cap)"
date: 2026-12-13
---

# 🛠️ aircrack-ng

## 📖 Descrizione e Funzionamento

**Aircrack-ng** ([aircrack-ng.org](https://www.aircrack-ng.org)) è il motore di cracking offline della suite omonima. Analizza file di cattura `.cap` per ricavare chiavi **WEP** (tramite correlazione statistica degli IV) oppure eseguire attacchi a dizionario contro il **4-Way Handshake** di reti **WPA/WPA2-PSK**.

## 💻 Sintassi Base / Avvio

```bash
aircrack-ng -b <BSSID> <file.cap>
```

## 🚩 Opzioni, Flag e Moduli Principali

- `-b <BSSID>` → **Target BSSID:** Specifica il MAC dell'Access Point da crackare.
- `-w <wordlist>` → **Dizionario:** File wordlist per attacco a dizionario su handshake WPA/WPA2.

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Cracking chiave WEP da file di cattura

- **Obiettivo:** Recuperare la chiave WEP PSK in chiaro analizzando gli IV catturati.
- **Comando:**
  ```bash
  aircrack-ng -b 08:02:8E:D3:88:82 capture.cap
  ```
- **Output di esempio e lettura:**
  ```text
  Tested 924346 keys (got 99821 IVs)
  KEY FOUND! [ 56:7A:15:9E:A8 ]
  Decrypted correctly: 100%
  ```
  > **Analisi:** `KEY FOUND!` mostra la chiave WEP recuperata. Per WPA/WPA2 con wordlist, lo strumento confronta le chiavi derivate fino a trovare la PSK in chiaro.

## ⚠️ Note Operative, Limiti e Falsi Positivi

- **Privilegi e Requisiti:** Utente standard; analisi offline.
- **Limiti e Falsi Positivi:** Per WPA/WPA2, il successo dipende dalla presenza della password nella wordlist e dalla potenza CPU/GPU.

## 🛡️ Rilevamento e Difesa (Blue Team)

- Dismissione totale di WEP; adozione di **WPA3 (SAE)** o WPA2 con passphrase lunghe e complesse.

## 🔗 Argomenti Correlati

- **Teoria:** [[sicurezza-wireless-wep-wpa-e-rf]]
- **Tool correlati:** [[airmon-ng]] · [[airodump-ng]] · [[aireplay-ng]]
- **Playbook:** [[cracking-wep-e-handshake-wpa2]]
