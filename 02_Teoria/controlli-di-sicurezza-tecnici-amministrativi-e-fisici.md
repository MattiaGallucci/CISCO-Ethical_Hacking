---
tags: [theory, cybersec, governance-compliance]
aliases: [Controlli Tecnici, Controlli Amministrativi, Controlli Operativi, Controlli Fisici, Microsegmentazione, Zero-Trust, RBAC, SSDLC]
standards: [OWASP SAMM, NIST SP 800-50]
ports_protocols: []
date: 2026-12-14
---

# 🧠 Controlli di Sicurezza: Tecnici, Amministrativi, Operativi e Fisici

## 📖 Definizione e Principio di Funzionamento

La mitigazione delle vulnerabilità emerse durante un penetration test richiede l'implementazione coordinata di controlli tecnologici, procedurali, operativi e fisici.

## ⚙️ Anatomia Tecnica e Meccanismo

### 1. Controlli Tecnici
- **System Hardening:** Rimozione software superfluo, chiusura porte fisiche/logiche e servizi non necessari, patching.
- **Convalida Input & Query Parametrizzate:** Contro SQLi, Command Injection, XSS, CSRF, XXE.
- **MFA (Autenticazione a Più Fattori):** 4 fattori: *Qualcosa che conosci* (password/PIN), *che possiedi* (token/OTP), *che sei* (biometria), *dove ti trovi* (GPS/geofencing).
- **Crittografia, Patch & Secrets Management:** Cifratura password/token/API key, *Patch Management*, rotazione chiavi, gestione certificati e **Secrets Management** centralizzato (es. *AWS Secrets Manager*, *Google Cloud Secret Manager*) per eliminare credenziali *hardcoded*.
- **Microsegmentazione e Zero-Trust:** Supera i limiti delle VLAN tradizionali sul traffico **Est-Ovest** nei data center/cloud, imponendo isolamento *application-aware* a livello di VM/container: nessuna comunicazione è consentita senza policy esplicita.

### 2. Controlli Amministrativi
- **RBAC (*Role-Based Access Control*):** Autorizzazioni associate esclusivamente a ruoli/funzioni aziendali.
- **SSDLC (*Secure Software Development Lifecycle*):** Sicurezza integrata in ogni fase dello sviluppo; misurabile tramite **OWASP SAMM** (*Software Assurance Maturity Model*).
- **Politiche e Password:** Requisiti di complessità (con MFA prioritaria) e policy formali approvate, realizzabili e vincolanti.

### 3. Controlli Operativi
- **Rotazione Professionale**, **Restrizioni Orarie** sugli accessi critici, **Vacanze Obbligatorie** (per rilevare frodi interne) e **Formazione/Sensibilizzazione** secondo **NIST SP 800-50**.

### 4. Controlli Fisici
- **Atrio/Vestibolo (*Mantrap*):** Due porte interbloccate contro il *tailgating*.
- **Controlli Biometrici** e **Videosorveglianza (CCTV)**.

## 🔗 Collegamenti

- **Strumenti e Comandi:** [[dradis]]
- **Concetti correlati:** [[reporting-e-comunicazione-pentest]] · [[sicurezza-fisica-e-controllo-accessi]] · [[governance-del-rischio]]
- **Playbook:** N/D
