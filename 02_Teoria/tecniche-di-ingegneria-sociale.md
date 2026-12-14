---
tags: [theory, cybersec, social-engineering]
aliases: [Social Engineering, Phishing, Spear Phishing, Whaling, Vishing, Smishing, Pretexting, Watering Hole, USB Drop Key]
standards: []
ports_protocols: [SMTP/25, HTTP/80, HTTPS/443, VoIP]
date: 2026-12-13
---

# 🧠 Tecniche di Ingegneria Sociale

## 📖 Definizione e Principio di Funzionamento

L'**ingegneria sociale** integra tre componenti: **influenza**, **interrogatorio** e **impersonificazione**, sfruttando sistematicamente l'anello più debole della sicurezza: il fattore umano. Un elemento centrale è l'**estorsione informativa**, ovvero l'estrazione indiretta di dati sensibili senza richieste esplicite sospette.

## ⚙️ Anatomia Tecnica e Meccanismo

### Interrogatorio e Analisi Comportamentale
- **Domande Aperte:** Esplorano punti di vista e obiettivi del target per espandere la raccolta dati.
- **Domande Chiuse:** Assumono il controllo della conversazione guidandola verso temi specifici.
- **Indicatori Fisiologici e Linguaggio del Corpo:** Postura e micro-movimenti, reazioni fisiologiche (pallore/rossore), contatto oculare, analisi vocale (tono/ritmo) e linguistica (lunghezza parole, pause).

### Pilastri Psicologici dell'Influenza
1. **Autorità:** Presentarsi con autorità legale, organizzativa o sociale per indurre obbedienza.
2. **Scarsità e Urgenza:** Creare urgenza/scadenze imminenti per bypassare il pensiero critico.
3. **Riprova Sociale (*Social Proof*):** Sfruttare la tendenza a imitare il comportamento degli altri.
4. **Simpatia e Apprezzamento (*Likeness*):** Creare affinità e legami di fiducia artificiali.
5. **Paura:** Spingere la vittima ad agire istantaneamente per evitare un evento dannoso.

## ⚔️ Vettori di Attacco e Varianti

### Variante 1: Pretexting e Impersonificazione
* **Dinamica:** Creazione di uno scenario fittizio (es. corriere logistico, supporto IT non richiesto, finti colloqui di lavoro lucrativi per far rivelare topologie di rete).

### Variante 2: Phishing, Spear Phishing e Whaling
* **Dinamica:** Email fraudolente generiche (*phishing*), mirate a gruppi/individui (*spear phishing*) o dirette ai vertici aziendali CEO/CFO con registro formale (*whaling*).
* **Esempio / Payload / Indicatori:** Allegati eseguibili camuffati (`.exe`, `.xz`, `.zip`, PDF con EXE embedded).

### Variante 3: Vishing (Voice Phishing) e Call Spoofing
* **Dinamica:** Truffe telefoniche con **caller ID spoofing** tramite tool come **SpoofApp**, **SpoofCard** (alterazione voce, registrazione, rumori di fondo) o piattaforme VoIP come **Asterisk**.

### Variante 4: Smishing (SMS Phishing)
* **Dinamica:** SMS fraudolenti (es. finte truffe Bitcoin o notifiche bancarie/e-commerce) con link a siti contraffatti.

### Variante 5: USB Drop Key
* **Dinamica:** Abbandono intenzionale di chiavette USB personalizzate (es. con chiavi o file evocativi). Studi empirici (Elie Bursztein, Univ. dell'Illinois) mostrano che il **98%** viene raccolto e nel **45%** dei casi l'utente interagisce con i file.

### Variante 6: Watering Hole (Pivot Attack)
* **Dinamica:** Ricognizione dei siti frequentati dai dipendenti → iniezione di script malevoli (JS) → reindirizzamento silenzioso (*pivot attack*) verso exploit → infezione e *foothold* nella rete aziendale.

## 💥 Impatto e Exploit Chaining

- **Impatto diretto:** Furto di credenziali, compromissione iniziale degli endpoint, accesso fisico non autorizzato.
- **Concatenamento:** Fornisce il punto d'appoggio (*foothold*) per movimenti laterali ed escalation dei privilegi.

## 🛡️ Hardening, Mitigazione e Rilevamento

- **Prevenzione / Hardening:** Formazione continua (*Security Awareness*), verifica out-of-band, divieto di collegare USB sconosciute, uso di browser virtuali isolati e scansioni regolari contro iniezioni web.
- **Rilevamento (Detection):** Filtri anti-phishing, SPF/DKIM/DMARC, EDR contro esecuzione di allegati/script da USB o PDF.

## 🔗 Collegamenti

- **Strumenti e Comandi:** [[setoolkit]] · [[beef]]
- **Concetti correlati:** [[pharming-e-manipolazione-dns]] · [[sicurezza-fisica-e-controllo-accessi]] · [[ricognizione-attiva-e-passiva]]
- **Playbook:** [[campagna-spear-phishing-con-set]]
