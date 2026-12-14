---
tags: [playbook, cybersec, ricognizione-osint]
prerequisites: [Connettività Internet, Dominio target nello scope]
date: 2026-12-13
---

# 🎯 Ricognizione Passiva e OSINT su Dominio

## 📋 Obiettivo e Prerequisiti
- **Scopo:** Costruire un dossier completo sull'infrastruttura esterna, sui sottodomini, sul cloud provider, sulle credenziali esposte e sui metadati di un dominio target senza interagire invasivamente con i sistemi.
- **Prerequisiti:** Dominio target autorizzato nello *scope*; opzionali API key per moduli avanzati.

## 🔄 Flusso Operativo Passo-Passo

### Fase 1: Mappatura DNS e Risoluzione IP
* **Strumento:** [[dig]] · [[host]] · [[dnsrecon]]
* **Azione:**
  ```bash
  dig <dominio>
  dig <dominio> mx
  host <dominio>
  dnsrecon -d <dominio>
  ```
* **Risultato atteso:** Identificazione di record `A`, `MX`, `NS`, `TXT/SPF`, `DNSKEY` e sottodomini principali.

### Fase 2: Verifica Titolarità e Cloud Provider
* **Strumento:** [[whois]]
* **Azione:**
  ```bash
  whois <dominio>
  whois <IP_risolto> | grep OrgName
  ```
* **Risultato atteso:** Individuazione dei contatti tecnici/amministrativi e verifica se gli IP appartengono al target o a un provider cloud (es. AWS).

### Fase 3: Automazione OSINT ed Enumerazione Sottodomini
* **Strumento:** [[recon-ng]] · [[shodan]]
* **Azione:**
  ```bash
  recon-ng
  # modules load recon/domains-hosts/bing_domain_web -> options set SOURCE <dominio> -> run
  ```
* **Risultato atteso:** Popolamento del database interno con sottodomini aggiuntivi e verifica su Shodan di eventuali servizi esposti.

### Fase 4: Ricerca Credenziali Esposte e Analisi Metadati
* **Strumento:** [[h8mail]] · [[exiftool]]
* **Azione:**
  ```bash
  h8mail -t <email_target>
  exiftool <file_scaricato>
  ```
* **Risultato atteso:** Individuazione di password compromesse in breach pubblici e di metadati Exif (dispositivi, software, coordinate GPS) nei file pubblici.

## 🔗 Riferimenti

- **Tool utilizzati:** [[dig]] · [[host]] · [[dnsrecon]] · [[whois]] · [[recon-ng]] · [[shodan]] · [[h8mail]] · [[exiftool]]
- **Teoria sottostante:** [[ricognizione-attiva-e-passiva]]
