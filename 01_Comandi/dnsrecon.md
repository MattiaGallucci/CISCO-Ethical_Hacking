---
tags: [tool, cybersec, ricognizione-osint]
aliases: []
ports_protocols: [DNS/53]
privileges: "user"
opsec_noise: "Passivo/Medio (interroga server DNS pubblici; enumerazione standard)"
date: 2026-12-13
---

# 🛠️ dnsrecon

## 📖 Descrizione e Funzionamento

**DNSRecon** è uno strumento Python specializzato nell'automazione della raccolta sistematica dei record DNS di un dominio. Interroga i server DNS per estrarre chiavi DNSSEC, record SOA, Name Server (NS), Mail Exchanger (MX), indirizzi IPv4/IPv6 (A/AAAA), record TXT/SPF e record SRV.

## 💻 Sintassi Base / Avvio

```bash
dnsrecon -d <dominio>
```

## 🚩 Opzioni, Flag e Moduli Principali

- `-d <dominio>` → **Dominio target:** Specifica il dominio su cui eseguire l'enumerazione DNS generale.

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Enumerazione DNS generale di un dominio

- **Obiettivo:** Raccogliere tutti i record DNS principali (DNSKEY, SOA, NS, MX, A, SPF, TXT, SRV) di un dominio target.
- **Comando:**
  ```bash
  dnsrecon -d example.org
  ```
- **Output di esempio e lettura:**
  ```text
  [*] Performing General Enumeration of Domain: example.org
  [*] DNSSEC is configured for example.org
  [*] DNSKEYs:
  [*] NSEC3 ZSK RSASHA256 ...
  [*]   SOA ns-cloud-c1.googledomains.com 216.239.32.108
  [*]   NS ns-cloud-c1.googledomains.com 216.239.32.108
  [*]   MX aspmx.l.google.com 173.194.206.27
  [*]   A example.org 185.199.109.153
  [*]   SPF v=spf1 include:_spf.google.com ~all
  [*]   TXT example.org v=spf1 include:_spf.google.com ~all
  [*] Enumerating SRV Records
  [+] 0 Records Found
  ```
  > **Analisi:** Verificare la presenza di DNSSEC, i server autorevoli (NS), i server di posta (MX), gli IP esposti (A) e le policy anti-spoofing (SPF/TXT).

## ⚠️ Note Operative, Limiti e Falsi Positivi

- **Privilegi e Requisiti:** Eseguibile come utente standard; richiede connettività verso resolver DNS.
- **Limiti e Falsi Positivi:** L'enumerazione standard restituisce solo record pubblici configurati; sottodomini interni o non indicizzati richiedono tecniche aggiuntive (es. brute-force).

## 🛡️ Rilevamento e Difesa (Blue Team)

- Monitorare picchi anomali di query DNS (specialmente AXFR o brute-force di sottodomini) sui server DNS autorevoli.
- Limitare i trasferimenti di zona (Zone Transfer) ai soli server secondari autorizzati.

## 🔗 Argomenti Correlati

- **Teoria:** [[ricognizione-attiva-e-passiva]]
- **Tool correlati:** [[dig]] · [[host]] · [[whois]]
- **Playbook:** [[ricognizione-passiva-osint-dominio]]
