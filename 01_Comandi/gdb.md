---
tags: [tool, cybersec, exploitation]
aliases: [The GNU Project Debugger]
ports_protocols: []
privileges: "user"
opsec_noise: "Passivo (analisi locale di binari in runtime)"
date: 2026-12-14
---

# 🛠️ gdb

## 📖 Descrizione e Funzionamento

**GDB** (*The GNU Project Debugger*) è uno dei più diffusi debugger a riga di comando. Consente l'esecuzione controllata di un programma in runtime per individuare bug, impostare *breakpoint*, ispezionare i registri della CPU e la memoria e analizzare i crash durante attività di *Reverse Engineering* e sviluppo exploit.

## 💻 Sintassi Base / Avvio

```bash
N/D negli appunti
```

## 🚩 Opzioni, Flag e Moduli Principali

- `N/D negli appunti`

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Analisi runtime e debugging di un binario

- **Obiettivo:** Ispezionare registri, memoria e crash di un eseguibile compilato.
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
- **Limiti e Falsi Positivi:** N/D

## 🛡️ Rilevamento e Difesa (Blue Team)

- Compilare i binari con protezioni di memoria (ASLR, DEP/NX, Stack Canaries) e rimuovere i simboli di debug in produzione.

## 🔗 Argomenti Correlati

- **Teoria:** [[reverse-engineering-e-steganografia-avanzata]]
- **Tool correlati:** N/D
- **Playbook:** N/D
