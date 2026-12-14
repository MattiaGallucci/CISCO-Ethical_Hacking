---
tags: [theory, cybersec, ricognizione-osint]
aliases: [OSINT, Google Hacking, Google Dorks, Certificate Transparency]
standards: []
ports_protocols: [DNS/53, WHOIS/43, HTTP/80, HTTPS/443]
date: 2026-12-13
---

# 🧠 Ricognizione Attiva e Passiva (OSINT)

## 📖 Definizione e Principio di Funzionamento

La **ricognizione** è la fase iniziale di un penetration test volta a costruire un dossier analitico dettagliato sul bersaglio. Si divide in due paradigmi:
- **Ricognizione Passiva:** Opera senza interazione diretta con l'infrastruttura target, garantendo invisibilità e stabilità (ideale per reti di produzione critiche). Si basa su **OSINT** (*Open Source Intelligence*) e ascolto silente (*sniffing*).
- **Ricognizione Attiva:** Invia sonde dirette verso i sistemi target per sollecitare risposte e mappare infrastruttura, servizi e utenti (enumerazione di base, analisi servizi, *packet crafting*). Richiede cautela verso apparati fragili (stampanti, hardware datato) che possono subire crash.

## ⚙️ Anatomia Tecnica e Meccanismo

### Tecniche di Ricognizione Passiva e OSINT
1. **Analisi DNS e Whois:** Interrogazione di record `A`, `MX`, `NS`, `TXT/SPF` e proprietà dei blocchi IP per distinguere infrastrutture *self-hosted* da risorse cloud (es. AWS).
2. **Social Media Scraping e Inserzioni Lavorative:** Analisi di LinkedIn, Twitter/X, Facebook, Instagram e portali di recruitment (Indeed, CareerBuilder) per profilare dipendenti (**spear phishing**, **whaling**) e dedurre il *technology stack* aziendale (es. Cisco, Ansible, MongoDB).
3. **Certificate Transparency (CT):** Consultazione dei log pubblici di emissione certificati SSL/TLS ([certificate.transparency.dev](https://certificate.transparency.dev), `crt.sh`) per enumerare sottodomini. I certificati locali sono ispezionabili su Windows (`certmgr.msc`) o Linux (`/usr/share/ca-certificates/mozilla`).
4. **Violazioni Pregresse e Metadati:** Ricerca di credenziali esposte su Pastebin/Dark Web/GitHub e analisi dei metadati **Exif** in immagini e documenti.
5. **Google Hacking (Google Dorks) e GHDB:** Uso di operatori avanzati (`filetype:`, `inurl:`, `link:`, `intitle:`, `intext:`, `ext:`) e del **Google Hacking Database** ([exploit-db.com/google-hacking-database](https://www.exploit-db.com/google-hacking-database/)) per individuare log, password o directory esposte:
   ```text
   intext:JSESSIONID OR intext:PHPSESSID inurl:access.log ext:log
   "public $user =" | "public $password = " | "public $secret =" | "public $db =" ext:txt | ext:log -git
   ```
6. **Cache e Repository Pubblici:** Consultazione della **Wayback Machine** ([archive.org/web](https://archive.org/web)) per versioni storiche dei siti e analisi di **GitHub** / **GitLab** per codice sorgente e componenti open-source.

## ⚔️ Vettori di Attacco e Varianti

- **Finti colloqui di lavoro:** Utilizzati per indurre i candidati a rivelare dettagli riservati sulle architetture dei precedenti datori di lavoro.
- **Automazione OSINT:** Integrazione di API e moduli tramite framework come [[recon-ng]], [[shodan]] e [[h8mail]] (riferimento: [h4cker osint](https://github.com/The-Art-of-Hacking/h4cker/tree/master/osint)).

## 💥 Impatto e Exploit Chaining

- **Impatto diretto:** Mappatura completa della superficie d'attacco esterna, dei sottodomini, del *technology stack* e delle credenziali già compromesse senza generare alert.
- **Concatenamento:** I dati OSINT alimentano attacchi mirati di ingegneria sociale ([[setoolkit]]) o la fase successiva di [[enumerazione-e-scansione-porte]].

## 🛡️ Hardening, Mitigazione e Rilevamento

- **Prevenzione / Hardening:** Abilitare la *Whois Privacy*, sanitizzare i metadati Exif prima della pubblicazione, evitare di esporre segreti su repository pubblici e formare i dipendenti sull'eccessiva condivisione sui social.
- **Rilevamento (Detection):** Monitorare l'esposizione dei propri asset su Shodan, HaveIBeenPwned e log CT.

## 🔗 Collegamenti

- **Strumenti e Comandi:** [[dig]] · [[host]] · [[dnsrecon]] · [[whois]] · [[recon-ng]] · [[shodan]] · [[h8mail]] · [[exiftool]] · [[scapy]] · [[tshark]]
- **Concetti correlati:** [[enumerazione-e-scansione-porte]]
- **Playbook:** [[ricognizione-passiva-osint-dominio]]
