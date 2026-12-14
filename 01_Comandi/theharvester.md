---
tags: [tool, cybersec, ricognizione-osint]
aliases: []
ports_protocols: [HTTP/80, HTTPS/443, DNS/53]
privileges: "user"
opsec_noise: "Passivo (interroga motori di ricerca e fonti pubbliche)"
date: 2026-12-14
---

# 🛠️ theharvester

## 📖 Descrizione e Funzionamento

**theHarvester** è un tool a riga di comando per enumerare e aggregare e-mail, nomi utente, host, sottodomini e indirizzi IP da sorgenti pubbliche multiple (Google, Bing, LinkedIn, PGP, VirusTotal, crt.sh, Netcraft, Shodan, ecc.).

## 💻 Sintassi Base / Avvio

```bash
theharvester -d <dominio> -b <sorgente> [opzioni]
```

## 🚩 Opzioni, Flag e Moduli Principali

- `-d <dominio>` → **Dominio/Azienda:** Target da cercare.
- `-b <sorgente>` → **Data source:** `google`, `bing`, `linkedin`, `pgp`, `twitter`, `virustotal`, `crtsh`, `netcraft`, `all`, ecc.
- `-l <n>` → **Limit:** Limita il numero di risultati.
- `-s <n>` → **Start:** Risultato iniziale (default `0`).
- `-v` → **Verify:** Verifica gli hostname via risoluzione DNS e cerca virtual host.
- `-f` → **File:** Salva i risultati in HTML e XML.
- `-n` / `-c` / `-t` → **DNS:** Reverse query (`-n`), DNS brute force (`-c`), TLD expansion (`-t`).
- `-e <dns>` → **DNS Server:** Specifica il resolver DNS.
- `-h` → **Shodan:** Interroga Shodan sugli host scoperti.

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Raccolta email e sottodomini da fonti pubbliche

- **Obiettivo:** Estrarre email e host associati a un dominio.
- **Comando:**
  ```bash
  theharvester -d example.com -l 500 -b google -h results.html
  theharvester -d example.com -b pgp
  ```
- **Output di esempio e lettura:**
  ```text
  # Restituisce l'elenco di email, host e IP trovati dalle sorgenti selezionate.
  ```
  > **Analisi:** Utile per costruire liste di target per phishing o enumerazione iniziale.

## ⚠️ Note Operative, Limiti e Falsi Positivi

- **Privilegi e Requisiti:** Utente standard.
- **Limiti e Falsi Positivi:** Alcuni motori limitano il numero di risultati o applicano CAPTCHA/rate-limiting.

## 🛡️ Rilevamento e Difesa (Blue Team)

- Ridurre l'esposizione di email nominali su siti pubblici e PGP keyserver.

## 🔗 Argomenti Correlati

- **Teoria:** [[ricognizione-attiva-e-passiva]]
- **Tool correlati:** [[recon-ng]] · [[shodan]] · [[dig]]
- **Playbook:** [[ricognizione-passiva-osint-dominio]]
