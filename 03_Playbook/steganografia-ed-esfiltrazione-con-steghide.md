---
tags: [playbook, cybersec, post-exploitation]
prerequisites: [steghide installato, File contenitore immagine/audio]
date: 2026-12-14
---

# 🎯 Steganografia ed Esfiltrazione Dati con Steghide

## 📋 Obiettivo e Prerequisiti
- **Scopo:** Occultare un file contenente dati sensibili all'interno di un'immagine legittima per eludere il rilevamento durante il trasferimento ed estrarlo a destinazione.
- **Prerequisiti:** `steghide` installato (`sudo apt install steghide`).

## 🔄 Flusso Operativo Passo-Passo

### Fase 1: Embedding del Payload nell'Immagine
* **Strumento:** [[steghide]]
* **Azione:**
  ```bash
  steghide embed -ef secret.txt -cf cover.jpg
  ```
* **Risultato atteso:** Inserimento cifrato con passphrase di `secret.txt` dentro `cover.jpg`.

### Fase 2: Estrazione a Destinazione
* **Strumento:** [[steghide]]
* **Azione:**
  ```bash
  steghide extract -sf cover.jpg -xf extracted_data.txt
  cat extracted_data.txt
  ```
* **Risultato atteso:** Recupero integro del file originale sul sistema ricevente.

## 🔗 Riferimenti

- **Tool utilizzati:** [[steghide]]
- **Teoria sottostante:** [[post-sfruttamento-persistenza-e-pivoting]]
