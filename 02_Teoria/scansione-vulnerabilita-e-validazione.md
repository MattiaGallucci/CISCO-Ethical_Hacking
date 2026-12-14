---
tags: [theory, cybersec, network-scanning]
aliases: [Vulnerability Scanning, Backporting, Triage, Falsi Positivi]
standards: [CVE, HIPAA]
ports_protocols: [TCP, UDP]
date: 2026-12-13
---

# 🧠 Scansione delle Vulnerabilità e Validazione

## 📖 Definizione e Principio di Funzionamento

Gli **scanner di vulnerabilità automatizzati** identificano potenziali falle di sicurezza sui sistemi target attraverso un processo sequenziale in quattro fasi:
1. **Discovery:** Enumerazione di host e porte aperte (spesso tramite motori come Nmap).
2. **Fingerprinting applicativo:** Identificazione di tipologia e versione dei servizi (es. *banner grabbing*).
3. **Correlazione delle vulnerabilità:** Confronto tra le versioni rilevate e il database interno di vulnerabilità note (CVE).
4. **Reportistica:** Generazione del report, che include frequentemente **falsi positivi** da validare manualmente.

## ⚙️ Anatomia Tecnica e Meccanismo

### Tipologie di Scansione
- **Non Autenticate (*Unauthenticated*):** Prospettiva esterna senza credenziali; rileva solo servizi esposti in rete.
- **Autenticate (*Authenticated/Credentialed*):** Accesso con privilegi elevati (root/SYSTEM) via SSH o equivalenti per ispezionare patch e configurazioni locali (es. `[[netstat]]`), riducendo drasticamente i falsi positivi.
- **Discovery / Full / Stealth / Compliance:** Dalle scansioni leggere di mappatura alle suite complete (es. categorie di plugin Nessus), fino alle scansioni silenziose (*stealth* o *passive* tramite analisi del traffico) e di conformità (es. policy HIPAA).

### Sfide Operative in Produzione
- **Pianificazione temporale:** Eseguire in finestre a basso utilizzo concordate.
- **Protocolli e Topologia:** Includere sia TCP che UDP; posizionare lo scanner vicino al target (stessa subnet/DMZ), evitando collegamenti WAN.
- **Banda, Query Throttling e Sistemi Fragili:** Ridurre i thread simultanei e disabilitare plugin non pertinenti (es. plugin Windows su server Linux) o moduli DoS per non sovraccaricare reti limitate, stampanti di rete o dispositivi IoT.

## ⚔️ Vettori di Attacco e Varianti

- **Validazione e Backporting:** Distribuzioni come **Red Hat** applicano il **backporting** (patch di sicurezza su versioni numericamente datate). Gli scanner basati solo sul numero di versione generano falsi positivi; la convalida definitiva richiede la verifica manuale della versione, l'analisi CVE e il tentativo di **exploitation** reale (es. tramite [[msfconsole]]).

## 💥 Impatto e Exploit Chaining

- **Triage e Prioritizzazione:**
  1. **Gravità elevata e alta probabilità:** Se valida, il sistema potrebbe essere già compromesso (segnalare subito eventuali intrusioni attive).
  2. **Sistemi critici:** Anche falle "basse" su asset vitali possono essere concatenate in una **exploit chain**.
  3. **Impatto scalabile:** Vulnerabilità diffuse su un gran numero di sistemi.

## 🛡️ Hardening, Mitigazione e Rilevamento

- **Prevenzione / Hardening:** Preferire scansioni autenticate per ridurre i falsi positivi; applicare *query throttling* su asset fragili.
- **Rilevamento (Detection):** Monitorare i picchi di traffico generati dagli scanner attivi.

## 🔗 Collegamenti

- **Strumenti e Comandi:** [[nmap]] · [[nikto]] · [[netstat]] · [[msfconsole]]
- **Concetti correlati:** [[enumerazione-e-scansione-porte]] · [[classificazione-e-valutazione-vulnerabilita]]
- **Playbook:** [[enumerazione-attiva-rete-e-smb]]
