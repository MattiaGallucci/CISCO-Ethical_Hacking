---
tags: [tool, cybersec, windows-ad, post-exploitation]
aliases: [Sysinternals]
ports_protocols: [SMB/445]
privileges: "Administrator / SYSTEM"
opsec_noise: "Medio/Rumoroso (crea servizio temporaneo su SMB e genera log)"
date: 2026-12-14
---

# 🛠️ psexec

## 📖 Descrizione e Funzionamento

**PsExec** (parte della suite **Sysinternals**) è un'utility amministrativa legittima abusata come strumento **Living-off-the-Land (LotL)** per eseguire comandi remoti su sistemi Windows, modificare il registro ed effettuare *pivoting* nella LAN. L'output dei comandi viene rediretto localmente sullo schermo dell'attaccante.

Altri moduli Sysinternals usati in post-sfruttamento: `PsFile`, `PsGetSid`, `PsInfo`, `PsKill`, `PsList`, `PsLoggedOn`, `PsLogList`, `PsPassword`, `PsPing`, `PsService`, `PsShutdown`, `PsSuspend`.

## 💻 Sintassi Base / Avvio

```cmd
PsExec [\\target] [opzioni] <comando>
```

## 🚩 Opzioni, Flag e Moduli Principali

- `-i` → **Interactive:** Interagisce con la sessione utente sul sistema remoto.
- `-d` → **Don't wait:** Restituisce il controllo del terminale in modalità asincrona senza attendere la chiusura del processo.
- `-s` → **SYSTEM:** Esegue il processo con privilegi massimi `SYSTEM`.

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Esecuzione remota asincrona e avvio con privilegi SYSTEM

- **Obiettivo:** Avviare un processo interattivo sul target o aprire `regedit.exe` come `SYSTEM`.
- **Comando:**
  ```cmd
  PsExec VICTIM -d -i calc.exe
  PsExec -i -d -s regedit.exe
  ```
- **Output di esempio e lettura:**
  ```text
  # Esegue il processo sul target e restituisce immediatamente il prompt locale.
  ```
  > **Analisi:** `-s` consente l'accesso a chiavi di registro e aree protette bloccate agli utenti standard.

## ⚠️ Note Operative, Limiti e Falsi Positivi

- **Privilegi e Requisiti:** Richiede credenziali amministrative valide e accesso SMB (TCP 445) al target.
- **Limiti e Falsi Positivi:** Crea un servizio temporaneo (`PSEXESVC`) rilevabile da EDR/Event Logs.

## 🛡️ Rilevamento e Difesa (Blue Team)

- Monitorare la creazione di servizi `PSEXESVC` (Event ID 7045 / 4697) e limitare l'uso di SMB tra workstation.

## 🔗 Argomenti Correlati

- **Teoria:** [[infrastrutture-c2-e-living-off-the-land]] · [[post-sfruttamento-persistenza-e-pivoting]]
- **Tool correlati:** [[powershell]]
- **Playbook:** N/D
