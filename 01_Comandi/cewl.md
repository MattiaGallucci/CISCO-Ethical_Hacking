---
tags: [tool, cybersec, ricognizione-osint, exploitation]
aliases: [Custom Enterprise Wordlist generator]
ports_protocols: [HTTP/80, HTTPS/443]
privileges: "user"
opsec_noise: "Medio (crawling web sul sito target)"
date: 2026-12-14
---

# 🛠️ cewl

## 📖 Descrizione e Funzionamento

**CeWL** (*Custom Enterprise Wordlist generator*, [digi.ninja/projects/cewl.php](https://digi.ninja/projects/cewl.php)) è uno spider web che effettua il crawling di un sito aziendale fino a una profondità definita, estraendo tutte le parole uniche per generare una **wordlist personalizzata** mirata al target.

## 💻 Sintassi Base / Avvio

```bash
cewl -d <profondità> -m <lunghezza_min> -w <output_file> <URL>
```

## 🚩 Opzioni, Flag e Moduli Principali

- `-d <n>` → **Depth:** Profondità del crawling (es. `-d 2`).
- `-m <n>` → **Min word length:** Lunghezza minima delle parole estratte (es. `-m 5`).
- `-w <file>` → **Write:** Salva la wordlist nel file specificato.

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Generazione wordlist mirata da un sito web

- **Obiettivo:** Creare un dizionario contestualizzato per attacchi di password cracking.
- **Comando:**
  ```bash
  cewl -d 2 -m 5 -w words.txt https://example.org
  ```
- **Output di esempio e lettura:**
  ```text
  # Popola words.txt con le parole uniche estratte dalle pagine del sito.
  ```
  > **Analisi:** Aumenta l'efficacia di `[[john]]`, `[[hashcat]]` e `[[hydra]]` contro utenti dell'organizzazione.

## ⚠️ Note Operative, Limiti e Falsi Positivi

- **Privilegi e Requisiti:** Utente standard.
- **Limiti e Falsi Positivi:** N/D

## 🛡️ Rilevamento e Difesa (Blue Team)

- Vietare l'uso di password basate su termini aziendali o nomi di prodotti e imporre MFA.

## 🔗 Argomenti Correlati

- **Teoria:** [[attacchi-alle-credenziali-e-exploit-chaining]]
- **Tool correlati:** [[john]] · [[hashcat]] · [[hydra]]
- **Playbook:** [[cracking-password-offline-e-online]]
