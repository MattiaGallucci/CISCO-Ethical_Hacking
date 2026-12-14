---
tags: [tool, cybersec, exploitation]
aliases: []
ports_protocols: []
privileges: "user"
opsec_noise: "Passivo (cracking offline accelerato su GPU/CPU)"
date: 2026-12-14
---

# 🛠️ hashcat

## 📖 Descrizione e Funzionamento

**Hashcat** ([hashcat.net/hashcat](https://hashcat.net/hashcat)) è un motore avanzato di password cracking offline che sfrutta l'accelerazione hardware **GPU** tramite **OpenCL** o **CUDA** per calcolare milioni/miliardi di hash al secondo.

## 💻 Sintassi Base / Avvio

```bash
hashcat -m <tipo_hash> -a <modalità_attacco> -o <output_file> <file_hash> <wordlist>
```

## 🚩 Opzioni, Flag e Moduli Principali

- `-m <id>` → **Hash Type:** Specifica il formato dell'hash (es. `-m 0` per MD5).
- `-a <id>` → **Attack Mode:** Modalità di attacco (es. `-a 0` per attacco a dizionario).
- `-o <file>` → **Output:** Salva le password crackate su file.
- `--force` → **Force:** Ignora avvisi di compatibilità driver/OpenCL.
- `-O` → **Optimized Kernel:** Abilita kernel OpenCL ottimizzati (max lunghezza password 32).

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Cracking di hash MD5 con dizionario

- **Obiettivo:** Decifrare un elenco di hash MD5 salvando i risultati in `cracked_passwords`.
- **Comando:**
  ```bash
  hashcat --force -m 0 -a 0 -o cracked_passwords my_hashes my_list
  cat cracked_passwords
  ```
- **Output di esempio e lettura:**
  ```text
  Status...........: Cracked
  Recovered........: 3/3 (100.00%) Digests
  dc647eb65e6711e155375218212b3964:Password
  ```
  > **Analisi:** `Recovered: 3/3` conferma il cracking completo degli hash.

## ⚠️ Note Operative, Limiti e Falsi Positivi

- **Privilegi e Requisiti:** Utente standard; prestazioni ottimali con GPU dedicata.
- **Limiti e Falsi Positivi:** Dipende dalla qualità della wordlist o delle maschere.

## 🛡️ Rilevamento e Difesa (Blue Team)

- Utilizzare funzioni di derivazione chiave resistenti a GPU (Argon2, scrypt) e password robuste.

## 🔗 Argomenti Correlati

- **Teoria:** [[attacchi-alle-credenziali-e-exploit-chaining]]
- **Tool correlati:** [[john]] · [[rcrack]] · [[cewl]]
- **Playbook:** [[cracking-password-offline-e-online]]
