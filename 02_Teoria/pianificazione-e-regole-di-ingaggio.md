---
tags: [theory, cybersec, governance-compliance]
aliases: [Rules of Engagement, RoE, Scoping, Scope Creep, Red Team, Blue Team]
standards: []
ports_protocols: []
date: 2026-12-13
---

# 🧠 Pianificazione e Regole di Ingaggio (RoE)

## 📖 Definizione e Principio di Funzionamento

La **pianificazione** e la delimitazione dell'ambito operativo (**scoping**) costituiscono la fase preliminare critica di ogni penetration test. Esse garantiscono che l'attività rimanga legalmente autorizzata, tecnicamente sostenibile e allineata agli obiettivi del cliente.

In ambito organizzativo, la dinamica operativa coinvolge spesso il **Red Team** (esperti che simulano tattiche e procedure d'attacco per esporre vulnerabilità sistemiche) e il **Blue Team** (unità difensiva incaricata di protezione, monitoraggio **SOC** e risposta agli incidenti **CSIRT**).

## ⚙️ Anatomia Tecnica e Meccanismo

### Pilastri delle Rules of Engagement (RoE)
Il documento **RoE** formalizza le condizioni operative prima dell'avvio dei test:
- **Identificazione del Pubblico di Destinazione:** Definizione dei destinatari del report (governance come CISO/CIO/CTO o team tecnici) per calibrare registro e dettaglio, applicando il principio del *need-to-know*.
- **Confini Operativi e Tecniche Consentite:** Orari dei test, limiti di invasività (es. divieto di SQL injection su database di produzione) e distinzione tra **Allow-list** (target autorizzati: IP, **FQDN**, sottodomini) e **Deny-list** (asset critici esclusi, *out-of-scope*).
- **Canali e Protocolli di Escalation / Emergenza:** Flussi comunicativi prioritari e referenti contattabili in tempo reale in caso di disservizi o scoperta di compromissioni reali preesistenti (presenza di attori malevoli terzi).
- **Pianificazione Temporale:** Utilizzo di **Work Breakdown Structure (WBS)** per scomporre le attività e **Diagrammi di Gantt** per gestire cronologia e interdipendenze.

### Gestione dello Scope Creep
Lo **scope creep** ("sindrome del lavandino della cucina") è l'espansione incontrollata delle attività senza adeguamento di tempi e risorse, causata da carenze di *Change Management*, definizione incompleta dei requisiti o comunicazione carente. Ogni richiesta aggiuntiva va formalizzata tramite un nuovo **SOW** o integrazione contrattuale.

### Sicurezza delle Comunicazioni e Valutazione Puntuale
- **Trasferimento dati:** Utilizzo di canali cifrati (**SCP**, **SFTP**) per file sensibili; posta elettronica protetta da crittografia asimmetrica (**PGP** o **S/MIME**) per riservatezza, integrità e autenticazione.
- **Natura temporale:** Il test è una valutazione puntuale (*point-in-time assessment*), non una garanzia permanente. Il tester deve fornire strategie di mitigazione attuabili e concordare le tempistiche di ripristino (*remediation timelines*).

## ⚔️ Vettori di Attacco e Varianti

N/D negli appunti (metodologia di pre-ingaggio e governance).

## 💥 Impatto e Exploit Chaining

- **Impatto diretto:** Prevenzione di sconfinamenti non autorizzati, riduzione dei rischi di disservizio in produzione e tutela legale/professionale del team (supportata da *background checks* e assicurazione di responsabilità civile).
- **Concatenamento:** N/D

## 🛡️ Hardening, Mitigazione e Rilevamento

- **Prevenzione / Hardening:** Formalizzare sempre *Allow-list*, *Deny-list*, RoE e canali cifrati prima dell'inizio delle operazioni; applicare rigorosi protocolli di *Change Management* contro lo *scope creep*.
- **Rilevamento (Detection):** Monitorare costantemente i sistemi durante i test per distinguere le attività autorizzate del Red Team da eventuali intrusioni reali di terze parti.

## 🔗 Collegamenti

- **Strumenti e Comandi:** [[burp-suite]] · [[owasp-zap]]
- **Concetti correlati:** [[hacking-etico-e-penetration-testing]] · [[contrattualistica-e-aspetti-legali]] · [[governance-del-rischio]]
- **Playbook:** N/D
