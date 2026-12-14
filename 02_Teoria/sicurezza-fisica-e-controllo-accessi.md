---
tags: [theory, cybersec, social-engineering]
aliases: [Piggybacking, Tailgating, Mantrap, Dumpster Diving, Shoulder Surfing, Clonazione Badge]
standards: []
ports_protocols: [RF/RFID]
date: 2026-12-13
---

# 🧠 Sicurezza Fisica e Controllo degli Accessi

## 📖 Definizione e Principio di Funzionamento

La **sicurezza fisica** rappresenta il perimetro esterno della protezione dei dati; una violazione in questo strato può invalidare le più sofisticate difese logiche e digitali. Nelle operazioni di Red Team, la simulazione di attacchi fisici valuta la resilienza di edifici, varchi e personale.

## ⚙️ Anatomia Tecnica e Meccanismo

Gli attacchi fisici sfruttano la cortesia umana, la distrazione, la gestione impropria dei rifiuti o la debolezza dei sistemi di identificazione a radiofrequenza (RF).

## ⚔️ Vettori di Attacco e Varianti

### Variante 1: Piggybacking e Tailgating
* **Dinamica:**
  - **Piggybacking:** Accesso ad aree riservate seguendo una persona autorizzata con il suo consenso esplicito (es. tenere la porta aperta).
  - **Tailgating:** Ingresso al seguito di un utente legittimo senza il suo consenso o consapevolezza.

### Variante 2: Dumpster Diving
* **Dinamica:** Ricerca sistematica di PII, documenti tecnici, credenziali cartacee o hardware dismessi non cancellati all'interno di cassonetti e contenitori per il riciclaggio.

### Variante 3: Shoulder Surfing
* **Dinamica:** Osservazione diretta (in prossimità o a distanza con binocoli/telescopi, micro-telecamere o microfoni) di password e dati digitati su laptop o smartphone.

### Variante 4: Clonazione dei Badge e Contraffazione via OSINT
* **Dinamica:** Replica delle funzionalità RF delle tessere di prossimità tramite hardware/software dedicati, oppure creazione di badge visivamente contraffatti sfruttando foto pubblicate dai dipendenti sui social media (LinkedIn, Instagram).

## 💥 Impatto e Exploit Chaining

- **Impatto diretto:** Accesso fisico non autorizzato a server, uffici e data center; furto di credenziali o dispositivi.
- **Concatenamento:** L'accesso fisico consente l'inserimento di chiavette USB malevole (*USB drop*) o la connessione diretta alla rete interna.

## 🛡️ Hardening, Mitigazione e Rilevamento

- **Prevenzione / Hardening:**
  - **Vestiboli di controllo (*Mantrap*):** Due serie di porte interbloccate (la prima deve chiudersi prima che si apra la seconda) con MFA (badge + biometria).
  - **Distruzione certificata:** Trituratori industriali, incenerimento o ditte specializzate per documenti e supporti dismessi.
  - **Filtri per la privacy:** Applicati agli schermi per limitare l'angolo di visione.
  - **Policy Social Media:** Vietare la pubblicazione di foto dei badge aziendali.
- **Rilevamento (Detection):** Videosorveglianza ai varchi, audit dei log dei badge e sensibilizzazione del personale.

## 🔗 Collegamenti

- **Strumenti e Comandi:** [[setoolkit]]
- **Concetti correlati:** [[tecniche-di-ingegneria-sociale]] · [[ricognizione-attiva-e-passiva]]
- **Playbook:** N/D
