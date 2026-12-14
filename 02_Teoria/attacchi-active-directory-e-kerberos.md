---
tags: [theory, cybersec, windows-ad]
aliases: [Pass-the-Hash, PtH, Kerberos, Golden Ticket, Silver Ticket, Kerberoasting, LDAP]
standards: [RFC 4120]
ports_protocols: [Kerberos/88, LDAP/389, LDAPS/636]
date: 2026-12-13
---

# 🧠 Attacchi Active Directory, NTLM e Kerberos

## 📖 Definizione e Principio di Funzionamento

In **Active Directory (AD)** l'autenticazione si basa su **Kerberos** (RFC 4120, default da Windows 2000) e **NTLM** (NTLMv1/v2, usato per accessi via IP, trust tra foreste o blocchi Kerberos). AD utilizza inoltre **LDAP** per gestire i dati nella struttura gerarchica **DIT** (*Directory Information Tree*), dove ogni risorsa ha un **Distinguished Name (DN)**.

## ⚙️ Anatomia Tecnica e Meccanismo

### Ciclo di Autenticazione Kerberos (6 fasi)
Il **KDC** (*Key Distribution Center*) integra **AS** (*Authentication Server*) e **TGS** (*Ticket Granting Server*):
1. Il Client richiede autenticazione all'AS.
2. L'AS restituisce una chiave di sessione e un **TGT** (*Ticket Granting Ticket*).
3. Il Client presenta il TGT al TGS.
4. Il TGS rilascia un ticket di servizio specifico.
5. Il Client presenta il ticket al Server di destinazione.
6. Il Server valida il ticket e concede l'accesso.

## ⚔️ Vettori di Attacco e Varianti

### Variante 1: Pass-the-Hash (PtH)
* **Dinamica:** Windows archivia gli hash delle password nel file **SAM** o in AD (in memoria in `lsass.exe`). Poiché l'API `LsaLogonUser` accetta l'hash, l'attaccante inietta un hash estratto (con `[[mimikatz]]`) senza doverlo crackare.

### Variante 2: Golden Ticket e Silver Ticket
* **Golden Ticket:** Con l'hash dell'account `KRBTGT`, l'attaccante genera TGT validi per qualsiasi utente/risorsa (es. tramite `[[empire]]` / `[[mimikatz]]`), ottenendo la compromissione totale del dominio.
* **Silver Ticket:** Falsificazione di ticket di servizio specifici (es. `CIFS`, `HOST` per WMI/schtasks) usando l'hash dell'account di sistema del server (`$`), il SID del dominio e l'FQDN.

### Variante 3: Kerberoasting e Delega Non Vincolata
* **Kerberoasting:** Richiesta di ticket di servizio per account con **SPN** (*Service Principal Name*) senza privilegi di Domain Admin, per estrarre gli hash e crackarli offline.
* **Delega Kerberos non vincolata:** Permette a un server compromesso di impersonare gli utenti autenticati verso il resto della rete.

## 💥 Impatto e Exploit Chaining

- **Impatto diretto:** Movimento laterale, impersonificazione di utenti privilegiati, persistenza a livello di dominio.
- **Concatenamento:** Inizia spesso da dump in memoria (`lsass.exe`) o cattura hash (`[[avvelenamento-llmnr-nbt-ns-e-smb]]`).

## 🛡️ Hardening, Mitigazione e Rilevamento

- **Prevenzione / Hardening:** Disabilitare la delega non vincolata, usare password robuste per gli account SPN, abilitare *Credential Guard* e ruotare l'hash `krbtgt` in caso di compromissione.
- **Rilevamento (Detection):** Monitorare accessi a `lsass.exe`, richieste TGS anomale (Kerberoasting) e ticket con durate anomale (Golden Ticket).

## 🔗 Collegamenti

- **Strumenti e Comandi:** [[mimikatz]] · [[empire]] · [[msfconsole]]
- **Concetti correlati:** [[avvelenamento-llmnr-nbt-ns-e-smb]]
- **Playbook:** N/D
