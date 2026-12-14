---
tags: [theory, cybersec, post-exploitation]
aliases: [Persistenza, Pivoting, Movimento Laterale, Covering Tracks, Cleanup, Steganografia, WinRM]
standards: [NIST SP 800-88 Rev. 1]
ports_protocols: [RDP/3389, SMB/445, WinRM/5985, SSH/22]
date: 2026-12-14
---

# 🧠 Post-Sfruttamento, Persistenza, Pivoting e Cleanup

## 📖 Definizione e Principio di Funzionamento

La fase di **post-sfruttamento** consolida il posizionamento (*foothold*) sul sistema compromesso, garantisce la **persistenza** oltre i riavvii, abilita il **movimento laterale (pivoting)** verso la rete interna e si conclude con l'esfiltrazione dei dati e il **cleanup** finale.

## ⚙️ Anatomia Tecnica e Meccanismo

### 1. Vettori di Persistenza
- **Bind Shell vs Reverse Shell:** La *Bind Shell* apre una porta sul target (spesso bloccata da firewall inbound); la *Reverse Shell* origina dal target verso l'attaccante (elude i firewall).
- **Scheduled Tasks (`taskschd.msc`):** Pianificazione di task per persistenza, esfiltrazione asincrona (ore notturne/weekend) e **bypass UAC** con esecuzione `SYSTEM`.
- **Demoni/Servizi custom & Nuovi Account:** Servizi avviati al boot; creazione di account locali/di dominio con password robuste (per evitare abusi da terzi).
- **WinRM:** Abilitazione persistente tramite `Enable-PSRemoting -SkipNetworkProfileCheck -Force` (avvio al boot + eccezione Windows Firewall).

### 2. Pivoting, Segmentazione e Accesso Remoto
- **Pivoting & Tunneling:** Port forwarding, tunnel SSH/proxy o VPN per esporre la LAN interna.
- **Segmentazione:** L'efficacia del movimento laterale dipende dalle lacune di firewall, **VLAN/ACL** e **microsegmentazione** (Kubernetes/Docker).
- **Protocolli remoti abusati:** **RDP** (TCP 3389, es. `post/windows/manage/enable_rdp`), **Apple Remote Desktop**, **VNC**, **X Server Forwarding** e share **SMB**.
- **Escalation dei Privilegi:** *Verticale* (verso `root`/`Administrator`/`SYSTEM`) e *Orizzontale* (verso altro utente di pari livello).

### 3. Covering Tracks, Cleanup e Steganografia
- **Cleanup (obbligatorio nelle RoE):** Rimozione di account di test, file/binari/backdoor (cancellazione sicura secondo **NIST SP 800-88 Rev. 1**), ripristino configurazioni e cancellazione dati del cliente dopo la consegna del report.
- **Steganografia:** Occultamento di dati in file contenitore (immagini/audio) tramite `[[steghide]]` per eludere il monitoraggio di rete.

## 🔗 Collegamenti

- **Strumenti e Comandi:** [[nc]] · [[msfconsole]] · [[powershell]] · [[psexec]] · [[steghide]]
- **Concetti correlati:** [[infrastrutture-c2-e-living-off-the-land]] · [[attacchi-active-directory-e-kerberos]]
- **Playbook:** [[steganografia-ed-esfiltrazione-con-steghide]]
