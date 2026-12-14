---
tags: [tool, cybersec, sistema-rete]
aliases: []
ports_protocols: [TCP, UDP]
privileges: "user | root/sudo (necessario per vedere PID/Program name di tutti i processi)"
opsec_noise: "Passivo (comando locale di sistema)"
date: 2026-12-13
---

# 🛠️ netstat

## 📖 Descrizione e Funzionamento

**netstat** è un'utility di sistema per ispezionare le connessioni di rete attive, le porte in ascolto e i processi associati. Viene utilizzato durante le verifiche locali (o nelle scansioni autenticate) per validare quali servizi sono effettivamente esposti sull'host.

## 💻 Sintassi Base / Avvio

```bash
sudo netstat -tunap
```

## 🚩 Opzioni, Flag e Moduli Principali

- `-t` → **TCP:** Mostra le connessioni/porte TCP.
- `-u` → **UDP:** Mostra le connessioni/porte UDP.
- `-n` → **Numeric:** Mostra indirizzi IP e porte in formato numerico senza risoluzione DNS.
- `-a` → **All:** Mostra sia i socket in ascolto (`LISTEN`) che le connessioni stabilite.
- `-p` → **Program:** Mostra il PID e il nome del programma associato al socket (richiede `root` per i processi non propri).

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Confronto tra esecuzione senza privilegi e con privilegi di root

- **Obiettivo:** Identificare i servizi in ascolto e i relativi PID/processi su un host Linux.
- **Comando:**
  ```bash
  sudo netstat -tunap
  ```
- **Output di esempio e lettura:**
  ```text
  Proto Recv-Q Send-Q Local Address       Foreign Address  State    PID/Program name
  tcp        0      0 0.0.0.0:139         0.0.0.0:*        LISTEN   247/smbd
  tcp        0      0 0.0.0.0:445         0.0.0.0:*        LISTEN   247/smbd
  tcp        0      0 0.0.0.0:22          0.0.0.0:*        LISTEN   161/sshd
  ```
  > **Analisi:** Senza `sudo`, la colonna `PID/Program name` mostra `-` per i processi di altri utenti; con `sudo` rivela esattamente i demoni in ascolto (`smbd`, `sshd`, `docker-proxy`).

## ⚠️ Note Operative, Limiti e Falsi Positivi

- **Privilegi e Requisiti:** Richiede `sudo` per visualizzare i PID dei processi di sistema o di altri utenti.
- **Limiti e Falsi Positivi:** Mostra solo lo stato locale dell'host, non eventuali filtri firewall esterni.

## 🛡️ Rilevamento e Difesa (Blue Team)

- Utile per verificare localmente che non siano attivi servizi non autorizzati o porte in ascolto su `0.0.0.0` anziché su `127.0.0.1`.

## 🔗 Argomenti Correlati

- **Teoria:** [[scansione-vulnerabilita-e-validazione]]
- **Tool correlati:** [[nmap]]
- **Playbook:** N/D
