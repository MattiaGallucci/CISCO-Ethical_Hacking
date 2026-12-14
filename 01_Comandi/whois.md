---
tags: [tool, cybersec, ricognizione-osint]
aliases: []
ports_protocols: [WHOIS/43]
privileges: "user"
opsec_noise: "Passivo (interroga database pubblici dei registrar)"
date: 2026-12-13
---

# 🛠️ whois

## 📖 Descrizione e Funzionamento

**whois** è un'utility CLI che interroga i database pubblici dei registrar e dei Regional Internet Registry (RIR) tramite il protocollo WHOIS (porta TCP 43). Permette di identificare il titolare di un dominio, i contatti tecnici/amministrativi, i Name Server autorevoli e la proprietà dei blocchi di indirizzi IP (*network block routing*).

## 💻 Sintassi Base / Avvio

```bash
whois <dominio | indirizzo_IP>
```

## 🚩 Opzioni, Flag e Moduli Principali

- `<dominio | indirizzo_IP>` → **Target:** Dominio o IP di cui interrogare i record di registrazione.

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Identificazione contatti di dominio e privacy protection

- **Obiettivo:** Mappare i contatti tecnici/amministrativi o verificare se il dominio usa servizi di oscuramento della privacy.
- **Comando:**
  ```bash
  whois example.com | grep '@example.com'
  ```
- **Output di esempio e lettura:**
  ```text
  Registrant Email: infosec@example.com
  Admin Email: infosec@example.com
  Tech Email: infosec@example.com
  ```
  > **Analisi:** Il reindirizzamento dei contatti verso un indirizzo dedicato alla sicurezza (`infosec@`) evita l'esposizione di singoli dipendenti.

### 2. Verifica della titolarità di un IP e identificazione del Cloud Provider

- **Obiettivo:** Determinare se un indirizzo IP appartiene al target o a un provider cloud (es. AWS).
- **Comando:**
  ```bash
  whois 3.230.129.93 | grep OrgName
  ```
- **Output di esempio e lettura:**
  ```text
  OrgName:        Amazon Technologies Inc.
  OrgName:        Amazon Data Services NoVa
  ```
  > **Analisi:** Il campo `OrgName` rivela che l'infrastruttura è ospitata su Amazon Web Services anziché su server *self-hosted*.

## ⚠️ Note Operative, Limiti e Falsi Positivi

- **Privilegi e Requisiti:** Utente standard.
- **Limiti e Falsi Positivi:** Molti registrar oscurano i dati personali per conformità alla privacy (es. GDPR), mostrando solo contatti generici di abuso.

## 🛡️ Rilevamento e Difesa (Blue Team)

- Abilitare la *Whois Privacy Protection* e utilizzare indirizzi email di gruppo dedicati alla sicurezza (es. `infosec@`) anziché email nominali dei dipendenti.

## 🔗 Argomenti Correlati

- **Teoria:** [[ricognizione-attiva-e-passiva]]
- **Tool correlati:** [[dig]] · [[host]] · [[dnsrecon]]
- **Playbook:** [[ricognizione-passiva-osint-dominio]]
