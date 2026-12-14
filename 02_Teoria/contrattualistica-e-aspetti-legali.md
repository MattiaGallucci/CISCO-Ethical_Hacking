---
tags: [theory, cybersec, governance-compliance]
aliases: [SLA, SOW, MSA, NDA, Disclaimers, CFAA, Intesa di Wassenaar]
standards: [CFAA, Wassenaar Arrangement]
ports_protocols: []
date: 2026-12-13
---

# 🧠 Contrattualistica e Aspetti Legali

## 📖 Definizione e Principio di Funzionamento

L'architettura legale di un penetration test si fonda su strumenti contrattuali e vincoli giuridici che definiscono l'oggetto dell'incarico, le garanzie di prestazione, la riservatezza dei dati e la legittimità dell'azione. La mancata copertura contrattuale o la violazione delle leggi locali espone il professionista a gravi sanzioni civili e penali (es. ai sensi del *Computer Fraud and Abuse Act* statunitense, Sezione 1030(a)(5)(B)).

## ⚙️ Anatomia Tecnica e Meccanismo

### Strumenti Contrattuali Principali
- **Master Service Agreement (MSA):** Contratto quadro che definisce i termini generali della collaborazione, accelerando le negoziazioni per incarichi ricorrenti.
- **Statement of Work (SOW):** Piano operativo dettagliato dell'ingaggio (cronogrammi, consegna report, perimetro, ubicazione fisica/logica dei sistemi, requisiti tecnici).
- **Service Level Agreement (SLA):** Definisce parametri minimi/massimi delle prestazioni, metriche di qualità, tempistiche e costi.
- **Clausole di Esclusione di Responsabilità (Disclaimers):** Contestualizzano i risultati in uno *snapshot* temporale preciso, chiarendo che nessun sistema è definitivamente immune da compromissioni future.

### Riservatezza e Non-Disclosure Agreement (NDA)
Il tester è tenuto a proteggere le informazioni confidenziali e a procedere alla **cancellazione sicura** di ogni record dai propri sistemi al termine dell'incarico. L'**NDA** si classifica in:
1. **Unilaterale:** Impegna una sola parte (tipicamente il tester) alla non divulgazione.
2. **Bilaterale (reciproco):** Impegna entrambe le parti nello scambio protetto di informazioni.
3. **Multilaterale:** Coinvolge tre o più entità (es. cliente, tester e fornitore terzo) quando il test impatta infrastrutture di partner esterni.

### Restrizioni sull'Esportazione (Intesa di Wassenaar)
L'**Intesa di Wassenaar** (sottoscritta da oltre 40 Paesi) controlla l'esportazione di armi convenzionali e tecnologie sensibili a duplice uso (*dual-use goods*), tra cui alcuni software di crittografia e strumenti di sicurezza.

## ⚔️ Vettori di Attacco e Varianti

N/D negli appunti (quadro giuridico e contrattuale).

## 💥 Impatto e Exploit Chaining

- **Impatto diretto:** Protezione legale reciproca tra cliente e fornitore, prevenzione di contenziosi e conformità alle leggi internazionali sull'esportazione di tecnologie.
- **Concatenamento:** N/D

## 🛡️ Hardening, Mitigazione e Rilevamento

- **Prevenzione / Hardening:** Redigere contratti chiari con il supporto di consulenti legali specializzati; ottenere autorizzazioni scritte inequivocabili prima di qualsiasi test; verificare le normative locali sull'esportazione di tool crittografici.
- **Rilevamento (Detection):** Verificare la presenza di NDA, SOW e autorizzazioni firmate nelle checklist di pre-ingaggio.

## 🔗 Collegamenti

- **Strumenti e Comandi:** N/D
- **Concetti correlati:** [[pianificazione-e-regole-di-ingaggio]] · [[conformita-regolamentare-e-normative]] · [[hacking-etico-e-penetration-testing]]
- **Playbook:** N/D
