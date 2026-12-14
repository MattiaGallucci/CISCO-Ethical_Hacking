---
tags: [tool, cybersec, ricognizione-osint]
aliases: []
ports_protocols: [HTTP/80, HTTPS/443]
privileges: "user"
opsec_noise: "Passivo (interroga database pubblici e dump locali)"
date: 2026-12-13
---

# 🛠️ h8mail

## 📖 Descrizione e Funzionamento

**h8mail** è uno strumento OSINT in Python progettato per la ricerca di indirizzi email e password compromesse all'interno di database di violazioni pubbliche (es. HaveIBeenPwned, Snusbase, Dehashed, Hunter.io) o archivi di breach locali (in chiaro o compressi `.tar.gz`).

## 💻 Sintassi Base / Avvio

```bash
pip3 install h8mail
h8mail -t <target_email> [opzioni]
```

## 🚩 Opzioni, Flag e Moduli Principali

- `-t, --targets` → **Target:** Email o file contenente liste di email/pattern.
- `-u, --url` → **URL:** Estrae email dalle pagine web specificate (richiede `http://` o `https://`).
- `-q, --custom-query` → **Query personalizzata:** Ricerca per username, password, IP, hash o dominio.
- `--loose` → **Ricerca libera:** Disabilita il riconoscimento stretto dei pattern email.
- `-c, --config` → **File di configurazione:** Specifica il file con le API key (Snusbase, HaveIBeenPwned, Dehashed, Hunter.io, ecc.).
- `-o, --output` / `-j, --json` → **Esportazione:** Salva i risultati in formato CSV (`-o`) o JSON (`-j`).
- `-bc, --breachcomp` → **BreachCompilation:** Percorso alla cartella torrent BreachCompilation.
- `-sk, --skip-defaults` → **Salta default:** Salta i controlli su Scylla e HunterIO (ideale per scansioni locali).
- `-k, --apikey` → **API Key CLI:** Passa opzioni di configurazione in formato `"K=V,K=V"`.
- `-lb, --local-breach` / `-gz, --gzip` → **Breach locali:** Scansiona file/cartelle locali in chiaro (`-lb`) o compressi `.tar.gz` (`-gz`) in multiprocesso.
- `-sf, --single-file` → **Singolo file:** Disabilita la ricerca concorrente per stabilità su file grandi e mostra la progress bar.
- `-ch, --chase` / `--power-chase` → **inseguimento email:** Aggiunge email correlate da Hunter.io (`-ch`) o da tutte le API (`--power-chase`).
- `--hide` → **Mascheramento:** Mostra solo i primi 4 caratteri delle password trovate (utile per demo/report).
- `--debug` → **Debug:** Stampa informazioni di debug delle richieste.
- `-g, --gen-config` → **Genera config:** Crea il template `h8mail_config.ini` nella directory corrente.

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Installazione e verifica opzioni

- **Obiettivo:** Installare `h8mail` tramite `pip3` e visualizzare i parametri disponibili.
- **Comando:**
  ```bash
  pip3 install h8mail
  h8mail -h
  ```
- **Output di esempio e lettura:**
  ```text
  Successfully installed h8mail-2.5.5
  usage: h8mail [-h] [-t USER_TARGETS ...] [-u USER_URLS ...] [-q USER_QUERY] ...
  ```
  > **Analisi:** Conferma l'installazione e mostra le opzioni per query online tramite API (`-c`, `-k`) o offline su dump locali (`-lb`, `-gz`).

## ⚠️ Note Operative, Limiti e Falsi Positivi

- **Privilegi e Requisiti:** Utente standard; molte fonti online richiedono chiavi API valide.
- **Limiti e Falsi Positivi:** Le password trovate potrebbero essere obsolete se l'utente ha già effettuato la rotazione delle credenziali.

## 🛡️ Rilevamento e Difesa (Blue Team)

- Monitorare l'esposizione di credenziali aziendali su servizi di breach intelligence, imporre la rotazione immediata delle password compromesse e abilitare l'MFA.

## 🔗 Argomenti Correlati

- **Teoria:** [[ricognizione-attiva-e-passiva]]
- **Tool correlati:** [[recon-ng]]
- **Playbook:** [[ricognizione-passiva-osint-dominio]]
