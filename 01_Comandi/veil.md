---
tags: [tool, cybersec, exploitation]
aliases: [Veil-Framework]
ports_protocols: []
privileges: "user"
opsec_noise: "Passivo (generazione payload offuscati offline per AV evasion)"
date: 2026-12-14
---

# 🛠️ veil

## 📖 Descrizione e Funzionamento

**Veil** ([github.com/Veil-Framework/Veil](https://github.com/Veil-Framework/Veil)) è un framework offensivo progettato per generare payload in grado di eludere il rilevamento statico ed euristico degli antivirus (*AV evasion*). Si integra con **Metasploit** (`[[msfconsole]]`) generando anche il file di risorsa `.rc` per il listener.

## 💻 Sintassi Base / Avvio

```bash
veil
```

## 🚩 Opzioni, Flag e Moduli Principali

- `1` (`Evasion`) → **Modulo Evasion:** Accede ai payload per AV evasion.
- `list` → **Elenco payload:** Mostra tutti i payload disponibili suddivisi per linguaggio.
- `generate` → **Generazione:** Compila e offusca il payload dopo aver impostato `LHOST`/`LPORT`.

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Generazione di un payload Meterpreter offuscato

- **Obiettivo:** Compilare un payload Reverse TCP in Python con relativo script `.rc` per Metasploit.
- **Comando:**
  ```text
  veil -> 1 (Evasion) -> list -> use <payload> -> set LHOST <IP> -> generate
  ```
- **Output di esempio e lettura:**
  ```text
  # Mostra i percorsi dell'eseguibile compilato, del codice sorgente e del file .rc.
  ```
  > **Analisi:** Il file `.rc` può essere passato direttamente a `msfconsole -r <file>.rc`.

## ⚠️ Note Operative, Limiti e Falsi Positivi

- **Privilegi e Requisiti:** Utente standard.
- **Limiti e Falsi Positivi:** Gli EDR moderni analizzano anche il comportamento a runtime oltre alle firme statiche.

## 🛡️ Rilevamento e Difesa (Blue Team)

- Utilizzare EDR con analisi comportamentale, AMSI e controllo delle applicazioni (AppLocker/WDAC).

## 🔗 Argomenti Correlati

- **Teoria:** [[infrastrutture-c2-e-living-off-the-land]]
- **Tool correlati:** [[msfconsole]]
- **Playbook:** N/D
