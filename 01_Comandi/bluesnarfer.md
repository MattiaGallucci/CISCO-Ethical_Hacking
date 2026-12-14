---
tags: [tool, cybersec, wireless-rf]
aliases: []
ports_protocols: [Bluetooth, OBEX]
privileges: "root/sudo"
opsec_noise: "Medio/Rumoroso (interazione Bluetooth diretta con il dispositivo target)"
date: 2026-12-13
---

# 🛠️ bluesnarfer

## 📖 Descrizione e Funzionamento

**Bluesnarfer** è un'utility a riga di comando per eseguire attacchi di **Bluesnarfing** su dispositivi Bluetooth vulnerabili nel raggio d'azione, consentendo di estrarre informazioni dal dispositivo (nome dispositivo, contatti, SMS, calendari, IMEI).

## 💻 Sintassi Base / Avvio

```bash
bluesnarfer -b <MAC_Bluetooth> [opzioni]
```

## 🚩 Opzioni, Flag e Moduli Principali

- `-b <MAC>` → **Target:** Indirizzo MAC Bluetooth del dispositivo bersaglio.
- `-i` → **Info:** Estrae informazioni di identificazione del dispositivo (es. nome).

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Estrazione del nome di un dispositivo Bluetooth

- **Obiettivo:** Interrogare un dispositivo Bluetooth tramite il suo indirizzo MAC per ottenerne il nome.
- **Comando:**
  ```bash
  bluesnarfer -b DE:AD:BE:EF:12:23 -i
  ```
- **Output di esempio e lettura:**
  ```text
  device name: target_phone
  ```
  > **Analisi:** Conferma l'accessibilità del dispositivo target via Bluetooth.

## ⚠️ Note Operative, Limiti e Falsi Positivi

- **Privilegi e Requisiti:** Richiede `root`/`sudo` e adattatore Bluetooth attivo nel raggio d'azione.
- **Limiti e Falsi Positivi:** Efficace principalmente su implementazioni Bluetooth legacy non aggiornate.

## 🛡️ Rilevamento e Difesa (Blue Team)

- Disattivare il Bluetooth quando non necessario, impostare la modalità "non rilevabile" (*non-discoverable*) e aggiornare il firmware dei dispositivi.

## 🔗 Argomenti Correlati

- **Teoria:** [[sicurezza-wireless-wep-wpa-e-rf]]
- **Tool correlati:** N/D
- **Playbook:** N/D
