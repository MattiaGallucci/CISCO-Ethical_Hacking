---
tags: [tool, cybersec, ricognizione-osint]
aliases: []
ports_protocols: [HTTP/80, HTTPS/443, DNS/53]
privileges: "user"
opsec_noise: "Passivo/Medio (interroga API esterne, motori di ricerca e DNS)"
date: 2026-12-13
---

# 🛠️ recon-ng

## 📖 Descrizione e Funzionamento

**Recon-ng** è un framework modulare scritto in Python per l'automazione della ricognizione web e della raccolta OSINT. La sua interfaccia a riga di comando è progettata sul modello di `msfconsole` (Metasploit), con supporto a workspace separati, database interno, integrazione tramite API e un *marketplace* centralizzato per scaricare e aggiornare i moduli.

## 💻 Sintassi Base / Avvio

```bash
recon-ng
```

## 🚩 Opzioni, Flag e Moduli Principali

- `help` → **Aiuto:** Mostra i comandi della console (`back`, `dashboard`, `db`, `keys`, `marketplace`, `modules`, `options`, `show`, `snapshots`, `spool`, `workspaces`).
- `marketplace search [keyword]` → **Ricerca moduli:** Elenca i moduli disponibili nel marketplace; le colonne `D` (Dependencies) e `K` (Keys) indicano rispettivamente dipendenze esterne e necessità di API key.
- `marketplace refresh` → **Aggiornamento indice:** Sincronizza gli indici locali con il repository remoto.
- `marketplace install <path>` → **Installazione:** Scarica e installa il modulo specificato (es. `recon/domains-hosts/bing_domain_web`).
- `modules search` → **Moduli locali:** Elenca i moduli già installati e pronti all'uso.
- `modules load <path>` → **Caricamento:** Carica un modulo nel contesto attivo.
- `info` → **Informazioni modulo:** Mostra descrizione, autore e opzioni richieste (es. `SOURCE`).
- `options set <OPZIONE> <VALORE>` → **Configurazione:** Imposta una variabile del modulo (es. `options set SOURCE example.org`).
- `run` → **Esecuzione:** Avvia il modulo configurato.

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Installazione ed esecuzione di un modulo di enumerazione sottodomini

- **Obiettivo:** Cercare, installare ed eseguire il modulo `bing_domain_web` per enumerare gli host di un dominio tramite Bing.
- **Comando:**
  ```bash
  recon-ng
  [recon-ng][default] > marketplace refresh
  [recon-ng][default] > marketplace search bing
  [recon-ng][default] > marketplace install recon/domains-hosts/bing_domain_web
  [recon-ng][default] > modules load recon/domains-hosts/bing_domain_web
  [recon-ng][default][bing_domain_web] > options set SOURCE example.org
  [recon-ng][default][bing_domain_web] > run
  ```
- **Output di esempio e lettura:**
  ```text
  [*] Host: bootcamp.example.org
  [*] Host: webapps.example.org
  -------
  SUMMARY
  -------
  [*] 4 total (0 new) hosts found.
  ```
  > **Analisi:** I risultati vengono salvati automaticamente nella tabella `hosts` del workspace corrente e possono essere esportati tramite i moduli `reporting/*` (CSV, HTML, JSON, XLSX, XML).

## ⚠️ Note Operative, Limiti e Falsi Positivi

- **Privilegi e Requisiti:** Utente standard; i moduli contrassegnati con `*` nella colonna `K` richiedono l'inserimento di chiavi API tramite il comando `keys`.
- **Limiti e Falsi Positivi:** I motori di ricerca possono applicare rate-limiting o blocchi temporanei (il modulo gestisce pause automatiche: `Sleeping to avoid lockout...`).

## 🛡️ Rilevamento e Difesa (Blue Team)

- Ridurre l'esposizione pubblica di sottodomini non necessari nei motori di ricerca e monitorare l'abuso di chiavi API o scraping automatizzato.

## 🔗 Argomenti Correlati

- **Teoria:** [[ricognizione-attiva-e-passiva]]
- **Tool correlati:** [[h8mail]] · [[shodan]] · [[msfconsole]]
- **Playbook:** [[ricognizione-passiva-osint-dominio]]
