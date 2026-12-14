---
tags: [theory, cybersec, governance-compliance]
aliases: [PCI DSS, HIPAA, GDPR, FedRAMP, GLBA, CCPA, NIST SP 800-57, Algoritmo di Luhn]
standards: [PCI DSS, HIPAA, FedRAMP, GDPR, GLBA, NY DFS 23 NYCRR 500, CCPA, NIST SP 800-57]
ports_protocols: []
date: 2026-12-13
---

# 🧠 Conformità Regolamentare e Normative

## 📖 Definizione e Principio di Funzionamento

La **conformità regolamentare (compliance)** guida il penetration testing verso la verifica dell'osservanza di standard legali e industriali obbligatori. In molti incarichi, il test serve a validare che i controlli tecnici e organizzativi proteggano adeguatamente dati finanziari, sanitari, personali o governativi.

## ⚙️ Anatomia Tecnica e Meccanismo

### 1. Settore Pagamenti: PCI DSS
Sviluppato dal PCI SSC ([pcisecuritystandards.org](https://www.pcisecuritystandards.org)), si applica a chiunque memorizzi, elabori o trasmetta il **PAN (Primary Account Number)** (fino a 19 cifre).
- **Ruoli chiave:** *Acquirer* (Acquirente), *ASV* (Approved Scanning Vendor), *Merchant* (Commerciante), *QSA* (Qualified Security Assessor), *PFI* (PCI Forensic Investigator), *Service Provider* (escluse telco passive).
- **Regole sui dati:** Il PAN e i dati accessori (nome titolare, scadenza, codice di servizio) vanno protetti con crittografia; i dati di autenticazione sensibili non vanno mai archiviati dopo l'autorizzazione. La validità numerica dei PAN (e IMEI) si verifica con l'**Algoritmo di Luhn** (modulo-10, 1954).
- **Supporto fisico:** Fronte con microchip, PAN, scadenza e titolare; retro con banda magnetica e codici di sicurezza (**CAV2**, **CID**, **CVC2**, **CVV2**).
- **Controlli tecnici chiave:** Segmentazione di rete (isolamento logico/fisico dell'ambiente carte), rimozione delle *vendor defaults*, complessità password, timeout di sessione, **MFA** e gestione delle chiavi crittografiche secondo **NIST SP 800-57** (Parte 1: Generale; Parte 2: Organizzazione; Parte 3: Application — [csrc.nist.gov/projects/key-management/key-management-guidelines](https://csrc.nist.gov/projects/key-management/key-management-guidelines)).

### 2. Settore Sanitario: HIPAA
Tutela le **ePHI (electronic Protected Health Information)**, ampliata da HITECH Act (2009), Norma sulla Notifica delle Violazioni e Regola Omnibus (2013). Coinvolge Operatori Sanitari, Piani Sanitari, Centri di Compensazione Sanitaria e *Business Associates* ([hhs.gov/hipaa/for-professionals/security/guidance/cybersecurity/index.html](https://www.hhs.gov/hipaa/for-professionals/security/guidance/cybersecurity/index.html)).

### 3. Settore Finanziario
- **GLBA (Gramm-Leach-Bliley Act):** Titolo V, Sez. 501(b) impone pentest periodici ([ftc.gov](https://www.ftc.gov/tips-advice/business-center/privacy-and-security/gramm-leach-bliley-act)); include banche e qualsiasi entità impegnata in attività finanziarie (mediatori mutui, concessionari con servizi finanziari, esattori, ecc.).
- **NY DFS (23 NYCRR Parte 500):** Richiede pentest annuali e vulnerability assessment semestrali ([dfs.ny.gov/industry_guidance/cybersecurity](https://www.dfs.ny.gov/industry_guidance/cybersecurity)).
- **FFIEC** e **FDIC** (Safeguards Act / FIL).

### 4. Privacy e Cloud Pubblico
- **GDPR** ([gdpr-info.eu](https://gdpr-info.eu)): Tutela dei dati personali nell'UE.
- **CCPA** ([oag.ca.gov/privacy/ccpa](https://oag.ca.gov/privacy/ccpa)): Tutela della privacy dei consumatori in California.
- **FedRAMP** ([fedramp.gov](https://www.fedramp.gov)): Standard federale USA per la sicurezza dei servizi cloud.

## ⚔️ Vettori di Attacco e Varianti

N/D negli appunti (quadri normativi e requisiti di audit).

## 💥 Impatto e Exploit Chaining

- **Impatto diretto:** La mancata conformità comporta sanzioni economiche severe, revoca dell'autorizzazione all'accettazione delle carte (PCI DSS) o responsabilità legali.
- **Concatenamento:** L'assenza di segmentazione di rete consente movimenti laterali da aree meno protette verso gli ambienti contenenti PAN o ePHI.

## 🛡️ Hardening, Mitigazione e Rilevamento

- **Prevenzione / Hardening:** Implementare segmentazione di rete rigorosa, rimuovere credenziali predefinite, applicare MFA, cifrare i dati sensibili a riposo e in transito e seguire il ciclo di vita delle chiavi (NIST SP 800-57).
- **Rilevamento (Detection):** Eseguire scansioni ASV periodiche, pentest annuali e audit QSA per verificare la conformità continua.

## 🔗 Collegamenti

- **Strumenti e Comandi:** N/D
- **Concetti correlati:** [[contrattualistica-e-aspetti-legali]] · [[governance-del-rischio]] · [[tipologie-e-prospettive-di-penetration-test]]
- **Playbook:** N/D
