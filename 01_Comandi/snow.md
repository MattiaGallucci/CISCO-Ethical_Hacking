---
tags: [tool, cybersec, post-exploitation]
aliases: []
ports_protocols: []
privileges: "user"
opsec_noise: "Passivo (steganografia testuale locale)"
date: 2026-12-14
---

# 🛠️ snow

## 📖 Descrizione e Funzionamento

**snow** ([github.com/mattkwan-zz/snow](https://github.com/mattkwan-zz/snow)) è un'utility specializzata nella **steganografia testuale** (*whitespace steganography*): permette di nascondere messaggi o file all'interno di normali testi ASCII inserendo spazi e tabulazioni invisibili alla fine delle righe senza alterare l'aspetto del testo nei lettori standard.

## 💻 Sintassi Base / Avvio

```bash
N/D negli appunti
```

## 🚩 Opzioni, Flag e Moduli Principali

- `N/D negli appunti`

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Occultamento di dati in file di testo ASCII

- **Obiettivo:** Nascondere informazioni sensibili sfruttando spazi e tabulazioni a fine riga.
- **Comando:**
  ```bash
  N/D negli appunti
  ```
- **Output di esempio e lettura:**
  ```text
  N/D negli appunti
  ```
  > **Analisi:** N/D negli appunti

## ⚠️ Note Operative, Limiti e Falsi Positivi

- **Privilegi e Requisiti:** Utente standard.
- **Limiti e Falsi Positivi:** Editor o formattatori che rimuovono i *trailing whitespace* distruggono il payload nascosto.

## 🛡️ Rilevamento e Difesa (Blue Team)

- Normalizzare i file di testo (rimozione whitespace finali) nei sistemi DLP.

## 🔗 Argomenti Correlati

- **Teoria:** [[reverse-engineering-e-steganografia-avanzata]]
- **Tool correlati:** [[steghide]]
- **Playbook:** N/D
