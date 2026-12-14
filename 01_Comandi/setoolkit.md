---
tags: [tool, cybersec, social-engineering]
aliases: [SET, Social-Engineer Toolkit]
ports_protocols: []
privileges: "root/sudo"
opsec_noise: "Rumoroso (rilevabile da filtri email/IDS/EDR e segnalazione utenti)"
date: 2026-12-13
---

# 🛠️ setoolkit

## 📖 Descrizione e Funzionamento

Il **Social-Engineer Toolkit (SET)** è un framework interattivo specializzato nella simulazione di attacchi di ingegneria sociale. Viene utilizzato durante le fasi di valutazione del fattore umano per testare la consapevolezza dei dipendenti di fronte a tentativi di manipolazione tramite diversi canali di comunicazione, tra cui e-mail (phishing), telefono e SMS.

L'obiettivo operativo del suo impiego in un penetration test non è sanzionare i singoli utenti, ma misurare l'efficacia dei programmi di sensibilizzazione aziendale e identificare lacune nei controlli di sicurezza legati al fattore umano.

Sviluppato da David Kennedy (TrustedSec) ([github.com/trustedsec/social-engineer-toolkit](https://github.com/trustedsec/social-engineer-toolkit)), SET è integrato nativamente in Kali Linux e Parrot Security e si interfaccia con **Metasploit** (`[[msfconsole]]`) per la generazione di payload C2 (Meterpreter, reverse VNC DLL, reverse TCP shell, bind TCP, Meterpreter Reverse HTTPS) e l'attivazione automatica dei listener.

## 💻 Sintassi Base / Avvio

```bash
setoolkit
```

## 🚩 Opzioni, Flag e Moduli Principali

- `1) Social-Engineering Attacks` → **Categoria principale:** Accede ai vettori di ingegneria sociale.
- `1) Spear-Phishing Attack Vectors` → **Vettore mirato:** Configura l'invio di email con allegati malevoli.
- `2) Create a FileFormat Payload` → **Generazione payload:** Automatizza l'inserimento di codice malevolo nei documenti (es. `13) Adobe PDF Embedded EXE Social Engineering` con `Use built-in BLANK PDF for attack`).
- `1) Windows Reverse TCP Shell` → **Payload di ritorno:** Configura una shell inversa verso IP e porta di ascolto (es. porta `1337` al posto della `443` standard).
- `1) E-Mail Attack Single Email Address` / `2) One-Time Use Email Template` → **Consegna SMTP:** Invio a singolo target con testo plaintext personalizzato, supporto a Gmail, server proprio o open relay (porta `25`), sender spoofing e flag di alta priorità.

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Simulazione di campagne di ingegneria sociale

- **Obiettivo:** Valutare la resilienza e la consapevolezza dei dipendenti rispetto a tentativi di manipolazione tramite e-mail, telefono o SMS.
- **Comando:**
  ```bash
  N/D negli appunti
  ```
- **Output di esempio e lettura:**
  ```text
  N/D negli appunti
  ```
  > **Analisi:** N/D negli appunti

### 2. Creazione di un PDF malevolo con Reverse TCP Shell e invio Spear-Phishing

- **Obiettivo:** Generare un documento PDF con eseguibile embedded, mascherarne il nome, inviarlo via SMTP spoofato e avviare il listener di ritorno.
- **Comando:**
  ```bash
  setoolkit
  # Menu: 1 (Social-Engineering Attacks) -> 1 (Spear-Phishing) -> 2 (Create a FileFormat Payload)
  # Exploit: 13 (Adobe PDF Embedded EXE) -> Use built-in BLANK PDF -> 1 (Windows Reverse TCP Shell)
  # Impostare LHOST, LPORT (es. 1337), rinominare il file -> 1 (Single Email) -> 2 (One-Time Template)
  ```
- **Output di esempio e lettura:**
  ```text
  [*] Payload generato e rinominato; configurazione SMTP (porta 25) e avvio listener automatico.
  ```
  > **Analisi:** All'apertura del PDF da parte della vittima, il binario embedded stabilisce una connessione reverse TCP verso il listener dell'attaccante.

## ⚠️ Note Operative, Limiti e Falsi Positivi

- **Privilegi e Requisiti:** Richiede autorizzazione formale esplicita nello scope dell'ingaggio prima di eseguire campagne verso dipendenti reali.
- **Limiti e Falsi Positivi:** L'efficacia del test dipende dalla fedeltà dello scenario simulato rispetto alle comunicazioni aziendali legittime e dalla collaborazione con il committente per evitare allarmi ingiustificati o danni reputazionali.

## 🛡️ Rilevamento e Difesa (Blue Team)

- Implementare programmi continui di *Security Awareness* per addestrare i dipendenti a riconoscere tentativi di phishing, vishing e smishing.
- Utilizzare filtri anti-phishing, meccanismi di autenticazione email (SPF, DKIM, DMARC) e procedure di verifica out-of-band per richieste sensibili.

## 🔗 Argomenti Correlati

- **Teoria:** [[hacking-etico-e-penetration-testing]] · [[tipologie-e-prospettive-di-penetration-test]] · [[tecniche-di-ingegneria-sociale]]
- **Tool correlati:** [[msfconsole]] · [[beef]]
- **Playbook:** [[campagna-spear-phishing-con-set]]
