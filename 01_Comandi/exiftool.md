---
tags: [tool, cybersec, ricognizione-osint]
aliases: [ExifTool]
ports_protocols: []
privileges: "user"
opsec_noise: "Passivo (analisi offline su file scaricati)"
date: 2026-12-13
---

# 🛠️ exiftool

## 📖 Descrizione e Funzionamento

**ExifTool** è un'utility a riga di comando per leggere, scrivere e manipolare i metadati incorporati in immagini (standard **Exif** - *Exchangeable Image File Format*) e documenti (Word, Excel, PowerPoint). Permette di estrarre dettagli tecnici senza interagire direttamente con il bersaglio.

## 💻 Sintassi Base / Avvio

```bash
exiftool <file>
```

## 🚩 Opzioni, Flag e Moduli Principali

- `<file>` → **File target:** Immagine o documento di cui estrarre i metadati.

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Estrazione di metadati Exif e coordinate GPS da un'immagine

- **Obiettivo:** Individuare dispositivo, versione software, data di creazione e posizione geografica (GPS) di uno scatto.
- **Comando:**
  ```bash
  exiftool IMG_4730.jpg
  ```
- **Output di esempio e lettura:**
  ```text
  Make                            : Apple
  Camera Model Name               : iPhone 12 Pro Max
  Software                        : 14.6
  Create Date                     : 2021:06:20 17:45:44
  GPS Altitude                    : 112.7 m Above Sea Level
  GPS Latitude                    : 35 deg 46' 78.6382" N
  GPS Longitude                   : 78 deg 38' 30.4793" W
  ```
  > **Analisi:** I campi `Make`, `Camera Model Name`, `Software` e `GPS Position` rivelano il dispositivo utilizzato, la versione del sistema operativo e le coordinate esatte in cui è stata scattata la foto.

## ⚠️ Note Operative, Limiti e Falsi Positivi

- **Privilegi e Requisiti:** Utente standard; analisi locale.
- **Limiti e Falsi Positivi:** Molti social network rimuovono automaticamente i metadati Exif al momento del caricamento delle immagini.

## 🛡️ Rilevamento e Difesa (Blue Team)

- Rimuovere sistematicamente i metadati (sanitizzazione Exif/XMP) da immagini e documenti prima della pubblicazione su siti web o portali pubblici.

## 🔗 Argomenti Correlati

- **Teoria:** [[ricognizione-attiva-e-passiva]]
- **Tool correlati:** [[recon-ng]]
- **Playbook:** [[ricognizione-passiva-osint-dominio]]
