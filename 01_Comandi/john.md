---
tags: [tool, cybersec, exploitation]
aliases: [John the Ripper, Johnny]
ports_protocols: []
privileges: "user"
opsec_noise: "Passivo (cracking offline su file di hash)"
date: 2026-12-14
---

# 🛠️ john

## 📖 Descrizione e Funzionamento

**John the Ripper (`john`)** è uno dei più diffusi strumenti di password cracking offline. Supporta attacchi a dizionario, regole di permutazione (`john.conf` / `john.ini`) e numerosi formati (`DES`, `MD5`, `sha512crypt`, `Blowfish`, `LM/NTLM`, `Kerberos`). Dispone anche di una GUI chiamata **Johnny**. I log vengono salvati in `~/.john/john.log`.

## 💻 Sintassi Base / Avvio

```bash
john [opzioni] <file_hash>
```

## 🚩 Opzioni, Flag e Moduli Principali

- `--list=formats` → **Formati:** Elenca tutti i formati crittografici supportati.
- `--wordlist <file>` → **Dizionario:** Specifica la wordlist (es. `/usr/share/wordlists/rockyou.txt`).
- `-show` / `--show` → **Mostra risultati:** Visualizza le password già crackate per il file di hash.
- `--format=<tipo>` → **Formato:** Forza un formato specifico (es. `--format=crypt`).

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Cracking di hash `/etc/shadow` e visualizzazione risultati

- **Obiettivo:** Decifrare hash `sha512crypt` estratti da `/etc/shadow`.
- **Comando:**
  ```bash
  john hashes
  john -show hashes
  john --wordlist mylist hashes_to_crack
  ```
- **Output di esempio e lettura:**
  ```text
  Loaded 3 password hashes with 3 different salts (sha512crypt, crypt(3) $6$)
  letmein           (ben)
  password          (chris)
  3 password hashes cracked, 0 left
  ```
  > **Analisi:** Mostra le password in chiaro associate a ciascun utente.

## ⚠️ Note Operative, Limiti e Falsi Positivi

- **Privilegi e Requisiti:** Utente standard (l'estrazione da `/etc/shadow` richiede `root`).
- **Limiti e Falsi Positivi:** Non supporta nativamente AES e SHA-2 nell'architettura di base standard.

## 🛡️ Rilevamento e Difesa (Blue Team)

- Imporre password lunghe e complesse, MFA e algoritmi di hashing lenti con salt (es. bcrypt/Argon2).

## 🔗 Argomenti Correlati

- **Teoria:** [[attacchi-alle-credenziali-e-exploit-chaining]]
- **Tool correlati:** [[hashcat]] · [[rcrack]] · [[cewl]]
- **Playbook:** [[cracking-password-offline-e-online]]
