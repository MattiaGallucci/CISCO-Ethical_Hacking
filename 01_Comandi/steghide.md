---
tags: [tool, cybersec, post-exploitation]
aliases: []
ports_protocols: []
privileges: "user"
opsec_noise: "Passivo (offuscamento steganografico locale)"
date: 2026-12-14
---

# 🛠️ steghide

## 📖 Descrizione e Funzionamento

**steghide** è uno strumento open-source per Linux (Debian/Kali) utilizzato per la **steganografia**: permette di nascondere (embed) e cifrare file sensibili all'interno di file contenitore legittimi (immagini/audio) senza alterarne l'aspetto visivo, per poi estrarli a destinazione.

## 💻 Sintassi Base / Avvio

```bash
sudo apt install steghide
steghide embed -ef <file_segreto> -cf <file_contenitore>
steghide extract -sf <stego_file> -xf <file_estratto>
```

## 🚩 Opzioni, Flag e Moduli Principali

- `embed` / `extract` / `info` / `encinfo` → **Azioni principali.**
- `-ef, --embedfile <file>` → **Embed file:** File da nascondere.
- `-cf, --coverfile <file>` → **Cover file:** File contenitore (es. `.jpg`).
- `-sf, --stegofile <file>` → **Stego file:** File risultante o da cui estrarre.
- `-xf, --extractfile <file>` → **Extract file:** Nome del file estratto.
- `-p, --passphrase <pass>` → **Passphrase:** Password per cifrare/decifrare i dati.
- `-e <alg>` (`none`), `-z <1-9>` / `-Z`, `-K`, `-N`, `-f`, `-q`, `-v` → **Cifratura, compressione e output.**

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Embedding ed estrazione di dati sensibili in un'immagine

- **Obiettivo:** Nascondere `secret.txt` in un'immagine `.jpg` ed estrarlo successivamente.
- **Comando:**
  ```bash
  steghide embed -ef secret.txt -cf logo.jpg
  steghide extract -sf logo.jpg -xf extracted_data.txt
  ```
- **Output di esempio e lettura:**
  ```text
  embedding "secret.txt" in "logo.jpg"... done
  wrote extracted data to "extracted_data.txt".
  ```
  > **Analisi:** Il file estratto conserva integralmente il contenuto originale.

## ⚠️ Note Operative, Limiti e Falsi Positivi

- **Privilegi e Requisiti:** Utente standard.
- **Limiti e Falsi Positivi:** Supporta formati specifici (es. JPEG, BMP, WAV, AU).

## 🛡️ Rilevamento e Difesa (Blue Team)

- Applicare DLP (Data Loss Prevention) e analisi steganografica su immagini in uscita da reti sensibili.

## 🔗 Argomenti Correlati

- **Teoria:** [[post-sfruttamento-persistenza-e-pivoting]]
- **Tool correlati:** N/D
- **Playbook:** [[steganografia-ed-esfiltrazione-con-steghide]]
