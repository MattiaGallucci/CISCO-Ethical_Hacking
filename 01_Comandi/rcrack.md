---
tags: [tool, cybersec, exploitation]
aliases: [RainbowCrack]
ports_protocols: []
privileges: "user"
opsec_noise: "Passivo (lookup offline su tabelle arcobaleno)"
date: 2026-12-14
---

# 🛠️ rcrack

## 📖 Descrizione e Funzionamento

**RainbowCrack (`rcrack`)** ([project-rainbowcrack.com](http://project-rainbowcrack.com)) accelera il password cracking offline utilizzando **tabelle arcobaleno** (*rainbow tables* precomputate `*.rt`, `*.rtc`), scambiando spazio su disco con cicli di CPU/GPU. Supporta `LM`, `NTLM`, `MD5`, `SHA1` e `SHA256`.

## 💻 Sintassi Base / Avvio

```bash
./rcrack <path_tabelle> -h <hash>
./rcrack <path_tabelle> -l <hash_list_file>
```

## 🚩 Opzioni, Flag e Moduli Principali

- `-h <hash>` → **Singolo hash.**
- `-l <file>` → **Lista hash.**
- `-lm <pwdump>` / `-ntlm <pwdump>` → **File pwdump LM/NTLM.**

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Lookup offline di hash tramite Rainbow Tables

- **Obiettivo:** Invertire rapidamente hash non salati usando tabelle precomputate.
- **Comando:**
  ```bash
  ./rcrack . -h 5d41402abc4b2a76b9719d911017c592
  ./rcrack . -l hash.txt
  ```
- **Output di esempio e lettura:**
  ```text
  # Restituisce la stringa in chiaro corrispondente all'hash trovato nella tabella.
  ```
  > **Analisi:** Efficace solo su hash privi di *salt* o con salt noto.

## ⚠️ Note Operative, Limiti e Falsi Positivi

- **Privilegi e Requisiti:** Utente standard; richiede tabelle arcobaleno compatibili.
- **Limiti e Falsi Positivi:** Inefficace contro hash con **salt** casuale (come `sha512crypt` o `bcrypt`).

## 🛡️ Rilevamento e Difesa (Blue Team)

- Utilizzare sempre algoritmi di hashing con **salt** univoco e casuale per ogni utente.

## 🔗 Argomenti Correlati

- **Teoria:** [[attacchi-alle-credenziali-e-exploit-chaining]]
- **Tool correlati:** [[john]] · [[hashcat]]
- **Playbook:** [[cracking-password-offline-e-online]]
