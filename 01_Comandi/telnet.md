---
tags: [tool, cybersec, network-scanning]
aliases: []
ports_protocols: [SMTP/25, TCP]
privileges: "user"
opsec_noise: "Medio (connessione TCP diretta in chiaro)"
date: 2026-12-13
---

# 🛠️ telnet

## 📖 Descrizione e Funzionamento

**telnet** è un client a riga di comando per stabilire connessioni TCP interattive in chiaro verso porte di servizio. In ambito offensivo viene utilizzato per interagire manualmente con servizi testuali come **SMTP** (porta 25) ed eseguire comandi nativi (`HELO`, `VRFY`, `EXPN`).

## 💻 Sintassi Base / Avvio

```bash
telnet <host> <porta>
```

## 🚩 Opzioni, Flag e Moduli Principali

- `<host> <porta>` → **Connessione:** Indirizzo IP/hostname e porta TCP di destinazione (es. `25`).

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Interrogazione manuale SMTP tramite comando VRFY

- **Obiettivo:** Verificare manualmente l'esistenza di account sul server SMTP.
- **Comando:**
  ```bash
  telnet 192.168.78.8 25
  VRFY sys
  VRFY admin
  ```
- **Output di esempio e lettura:**
  ```text
  220 mail.example.org ESMTP Postfix (Ubuntu)
  252 2.0.0 sys
  550 5.1.1 <admin>: Recipient address rejected: User unknown in local recipient table
  ```
  > **Analisi:** Il codice `252` conferma l'esistenza dell'utente `sys`; `550` indica utente inesistente.

## ⚠️ Note Operative, Limiti e Falsi Positivi

- **Privilegi e Requisiti:** Utente standard.
- **Limiti e Falsi Positivi:** Il traffico viaggia completamente in chiaro; molti server moderni disabilitano `VRFY`.

## 🛡️ Rilevamento e Difesa (Blue Team)

- Disabilitare `VRFY`/`EXPN` su SMTP e monitorare connessioni anomale sulla porta 25.

## 🔗 Argomenti Correlati

- **Teoria:** [[sicurezza-protocolli-rete-dns-snmp-smtp-ftp]]
- **Tool correlati:** [[smtp-user-enum]] · [[nmap]]
- **Playbook:** N/D
