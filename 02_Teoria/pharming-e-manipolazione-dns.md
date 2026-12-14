---
tags: [theory, cybersec, network-scanning, web-appsec]
aliases: [Pharming, DNS Poisoning]
standards: [DNS]
ports_protocols: [DNS/53, HTTP/80, HTTPS/443]
date: 2026-12-13
---

# 🧠 Pharming e Manipolazione del Traffico DNS

## 📖 Definizione e Principio di Funzionamento

Il **pharming** è una variante tecnica dell'impersonificazione in cui l'aggressore manipola l'infrastruttura di risoluzione dei nomi anziché interagire direttamente con l'utente. L'obiettivo è reindirizzare silenziosamente la vittima da un sito legittimo a una risorsa dannosa identica all'originale per esfiltrare credenziali o installare malware.

## ⚙️ Anatomia Tecnica e Meccanismo

Il pharming altera la mappatura tra nome di dominio (FQDN) e indirizzo IP, facendo sì che il browser della vittima contatti il server controllato dall'attaccante pur visualizzando l'URL legittimo.

## ⚔️ Vettori di Attacco e Varianti

### Variante 1: Modifica del file hosts
* **Dinamica:** Alterazione locale delle corrispondenze IP/dominio sul sistema operativo della vittima (es. tramite malware).

### Variante 2: Avvelenamento del DNS (DNS Poisoning)
* **Dinamica:** Inserimento di record DNS contraffatti all'interno delle cache dei server DNS o dei resolver intermedi.

### Variante 3: Sfruttamento di vulnerabilità DNS
* **Dinamica:** Attacco diretto ai server incaricati della risoluzione dei nomi per alterarne la configurazione o i record.

## 💥 Impatto e Exploit Chaining

- **Impatto diretto:** Furto di credenziali, intercettazione di sessioni e distribuzione di malware su larga scala senza necessità di clic su link di phishing.
- **Concatenamento:** Spesso combinato con siti clone per raccolta credenziali o con [[beef]] per l'hook del browser.

## 🛡️ Hardening, Mitigazione e Rilevamento

- **Prevenzione / Hardening:** Mantenere software e server DNS aggiornati, eseguire controlli antimalware regolari, modificare le password predefinite dei dispositivi di rete (inclusi router domestici) e adottare DNSSEC/HTTPS.
- **Rilevamento (Detection):** Monitorare modifiche non autorizzate al file `hosts` locale e anomalie nelle risposte DNS.

## 🔗 Collegamenti

- **Strumenti e Comandi:** [[dig]] · [[dnsrecon]] · [[beef]]
- **Concetti correlati:** [[tecniche-di-ingegneria-sociale]]
- **Playbook:** N/D
