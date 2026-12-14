---
tags: [theory, cybersec, governance-compliance]
aliases: [Threat Actors, Profili di Minaccia]
standards: []
ports_protocols: []
date: 2026-12-13
---

# 🧠 Attori della Minaccia (Threat Actors)

## 📖 Definizione e Principio di Funzionamento

Gli **attori della minaccia** (*Threat Actors*) sono i soggetti o gruppi che conducono attività offensive contro sistemi informatici. Per emulare correttamente un'offensiva realistica, l'hacker etico deve comprendere il profilo dei potenziali avversari, i quali differiscono sensibilmente per risorse finanziarie, obiettivi strategici, capacità tecniche e motivazioni di fondo.

## ⚙️ Anatomia Tecnica e Meccanismo

La profilazione degli avversari consente al penetration tester di modellare scenari di rischio aderenti alla realtà aziendale, selezionando Tattiche, Tecniche e Procedure (TTP) coerenti con il livello di minaccia atteso.

## ⚔️ Vettori di Attacco e Varianti

### Variante 1: Criminalità Organizzata
* **Dinamica:** Settore illegale altamente redditizio, composto da gruppi ben finanziati e motivati esclusivamente dalla monetizzazione dell'intrusione.
* **Esempio / Payload / Indicatori:** Impiego di tecniche sofisticate come campagne **ransomware** e furto di dati su larga scala.

### Variante 2: Hacktivisti
* **Dinamica:** Attori mossi da motivazioni ideologiche anziché finanziarie. Usano il cybercrimine per promuovere convinzioni politiche/sociali o danneggiare la reputazione di organizzazioni bersaglio.
* **Esempio / Payload / Indicatori:** Sottrazione e divulgazione pubblica di dati sensibili per causare imbarazzo o danni economici.

### Variante 3: Attacchi Sponsorizzati dagli Stati (Nation-State)
* **Dinamica:** Operazioni di cyber-spionaggio e guerra cibernetica condotte o finanziate da governi per sottrarre informazioni strategiche o destabilizzare infrastrutture critiche. Il cyberspazio è formalmente riconosciuto come dominio operativo militare da diverse nazioni.
* **Esempio / Payload / Indicatori:** Campagne persistenti e mirate contro infrastrutture critiche o enti governativi.

### Variante 4: Minacce Interne (Insider Threats)
* **Dinamica:** Rischi provenienti dall'interno dell'organizzazione stessa. Possono essere **accidentali** (dipendenti indotti con l'inganno a divulgare informazioni o cliccare link malevoli) oppure **intenzionali** (mossi da vendetta o avidità personale).
* **Esempio / Payload / Indicatori:** Abuso di privilegi legittimi, esfiltrazione interna o interazione con esche di ingegneria sociale.

## 💥 Impatto e Exploit Chaining

- **Impatto diretto:** Perdita economica diretta (estorsione/ransomware), danno reputazionale, compromissione di segreti industriali o strategici, interruzione di infrastrutture critiche.
- **Concatenamento:** Le minacce interne accidentali vengono spesso sfruttate come punto d'ingresso iniziale (tramite ingegneria sociale) da criminalità organizzata o attori statali.

## 🛡️ Hardening, Mitigazione e Rilevamento

- **Prevenzione / Hardening:** Modellare i test di sicurezza sui profili di minaccia rilevanti per il settore dell'organizzazione; applicare il principio del minimo privilegio per contenere le *insider threats* e formare il personale contro l'ingegneria sociale.
- **Rilevamento (Detection):** Correlare le anomalie comportamentali degli utenti interni e monitorare le TTP note degli avversari tramite framework come [[framework-e-standard-metodologici]] (es. MITRE ATT&CK).

## 🔗 Collegamenti

- **Strumenti e Comandi:** [[setoolkit]]
- **Concetti correlati:** [[hacking-etico-e-penetration-testing]] · [[framework-e-standard-metodologici]]
- **Playbook:** N/D
