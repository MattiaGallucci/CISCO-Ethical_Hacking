---
tags: [tool, cybersec, ricognizione-osint]
aliases: []
ports_protocols: [HTTP/80, HTTPS/443]
privileges: "user"
opsec_noise: "Passivo (interroga il database di scansioni globali di Shodan)"
date: 2026-12-13
---

# 🛠️ shodan

## 📖 Descrizione e Funzionamento

**Shodan** (`shodan.io`) è una piattaforma di ricerca specializzata nella scansione e nel monitoraggio continuo (24/7) dei dispositivi connessi a Internet. A differenza dei motori di ricerca web tradizionali, indicizza host, banner di servizio, dispositivi IoT, sistemi di controllo industriale e router, rendendo i dati interrogabili via web o tramite API.

Permette al penetration tester di mappare la superficie d'attacco esterna senza inviare pacchetti attivi direttamente al bersaglio, evitando il rilevamento da parte di IDS/IPS.

## 💻 Sintassi Base / Avvio

```bash
shodan init <API_KEY>
shodan stats <query>
shodan search <query>
```

## 🚩 Opzioni, Flag e Moduli Principali

- `init` / `info` / `myip` → **Configurazione:** Inizializza la CLI con API key, mostra info account o IP esterno.
- `stats <query>` / `count <query>` / `search <query>` → **Ricerca:** Statistiche aggregate per paese/organizzazione, conteggio o ricerca nel database.
- `host <IP>` / `honeyscore <IP>` / `radar` → **Analisi IP:** Dettagli completi di un IP o verifica honeypot.
- `scan` / `download` / `parse` / `stream` → **Scansione ed esportazione.**

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Identificazione di host vulnerabili, dispositivi IoT e sistemi critici esposti

- **Obiettivo:** Rilevare server con servizi obsoleti, webcam, sistemi ICS/SCADA o apparati erroneamente connessi alla rete pubblica.
- **Comando:**
  ```bash
  shodan stats smart install
  ```
- **Output di esempio e lettura:**
  ```text
  Top 10 Results for Facet: country
  US  6,644 | KR  2,637 | JP  1,783 ...
  Top 10 Results for Facet: org
  Korea Telecom  1,230 ...
  ```
  > **Analisi:** Fornisce la distribuzione geografica e per organizzazione dei dispositivi esposti senza inviare pacchetti al target.

## ⚠️ Note Operative, Limiti e Falsi Positivi

- **Privilegi e Requisiti:** Richiede registrazione/API key per query avanzate o integrazione in tool di terze parti.
- **Limiti e Falsi Positivi:** I dati potrebbero riflettere uno stato precedente all'ultima scansione di Shodan (non sempre in tempo reale).

## 🛡️ Rilevamento e Difesa (Blue Team)

- Utilizzare Shodan in ottica difensiva per verificare periodicamente quali asset aziendali risultano esposti pubblicamente per errore di configurazione e confinarli dietro VPN o firewall.

## 🔗 Argomenti Correlati

- **Teoria:** [[ricognizione-attiva-e-passiva]]
- **Tool correlati:** [[recon-ng]] · [[nmap]]
- **Playbook:** [[ricognizione-passiva-osint-dominio]]
