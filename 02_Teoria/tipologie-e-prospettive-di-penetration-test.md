---
tags: [theory, cybersec, governance-compliance]
aliases: [Black-box, White-box, Gray-box, Modello di Responsabilità Condivisa, Bug Bounty]
standards: [OWASP]
ports_protocols: []
date: 2026-12-13
---

# 🧠 Tipologie e Prospettive di Penetration Test

## 📖 Definizione e Principio di Funzionamento

La pratica del penetration testing si articola in diverse specializzazioni tecniche (ambiti di applicazione) e si differenzia in base alla quantità di informazioni preliminari condivise con il tester (prospettive di test o trasparenza dell'ambiente).

## ⚙️ Anatomia Tecnica e Meccanismo

### Ambiti di Applicazione

1. **Infrastruttura di Rete e Wireless:** Analisi della resilienza di switch, router, firewall e sistemi di supporto (AAA, IPS). In ambito wireless si cercano vulnerabilità nei protocolli di cifratura o configurazioni errate, producendo talvolta mappe termiche della distribuzione del segnale per individuare zone di esposizione non controllata.
2. **Test Applicativi e Risorse Cloud:** Analisi di debolezze logiche, di configurazione o di validazione degli input nei software e nei database di backend (riferimento: OWASP). In ambito Cloud (AWS, Azure, GCP) vige il **Modello di Responsabilità Condivisa** (es. [AWS Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model)), che ripartisce gli oneri di sicurezza tra Cloud Service Provider e cliente in base al modello (SaaS, PaaS, IaaS). È obbligatorio rispettare le policy del fornitore (es. [AWS Customer Support Policy for Penetration Testing](https://aws.amazon.com/security/penetration-testing)).
3. **Dimensioni Fisiche e Sociali:** Valutazione delle difese fisiche (guardie, cancelli, recinzioni) e della consapevolezza dei dipendenti tramite ingegneria sociale (e-mail, telefono, SMS) per migliorare la formazione aziendale.
4. **Programmi Bug Bounty:** Modello collaborativo su piattaforme come HackerOne o Bugcrowd in cui ricercatori segnalano vulnerabilità in cambio di riconoscimenti economici (riferimento community: [h4cker bug-bounties](https://github.com/The-Art-of-Hacking/h4cker/tree/master/bug-bounties)).

## ⚔️ Vettori di Attacco e Varianti

### Prospettive di Test (Trasparenza dell'Ambiente)

#### Variante 1: Test in Ambiente Sconosciuto (Black-box)
* **Dinamica:** Il tester riceve informazioni minime (es. nomi di dominio o indirizzi IP) e ricostruisce l'infrastruttura partendo da zero tramite dati pubblici. Utile per testare la prontezza reale del team di difesa (spesso non informato della tempistica).

#### Variante 2: Test in Ambiente Noto (White-box)
* **Dinamica:** Il tester dispone di conoscenza approfondita (diagrammi di rete, configurazioni, credenziali, codice sorgente). Massimizza il numero di falle individuate tramite audit interni e scansioni capillari, risultando efficiente in termini di costi e tempi.

#### Variante 3: Test in Ambiente Parzialmente Noto (Gray-box)
* **Dinamica:** Approccio ibrido con informazioni parziali (es. credenziali di accesso senza documentazione completa). Ideale per simulare un attaccante che ha già ottenuto un primo punto d'accesso (es. compromissione di un client) e deve eseguire **movimenti laterali (pivoting)** per valutare l'impatto di una violazione interna.

## 💥 Impatto e Exploit Chaining

- **Impatto diretto:** Valutazione mirata della superficie d'attacco fisica, wireless, applicativa, cloud o umana in base agli obiettivi dell'ingaggio.
- **Concatenamento:** Un test *Gray-box* consente di simulare direttamente la fase di post-compromissione e *pivoting* senza dover ripetere l'accesso iniziale.

## 🛡️ Hardening, Mitigazione e Rilevamento

- **Prevenzione / Hardening:** Verificare sempre i limiti contrattuali e le policy dei provider Cloud prima di avviare test; segmentare le reti per limitare il *pivoting*; integrare programmi di *Bug Bounty* come complemento ai pentest periodici.
- **Rilevamento (Detection):** Sfruttare i test *Black-box* per misurare i tempi reali di rilevamento e risposta (MTTD/MTTR) del Blue Team.

## 🔗 Collegamenti

- **Strumenti e Comandi:** [[setoolkit]]
- **Concetti correlati:** [[hacking-etico-e-penetration-testing]] · [[framework-e-standard-metodologici]]
- **Playbook:** N/D
