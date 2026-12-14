---
tags: [theory, cybersec, windows-ad]
aliases: [LLMNR Poisoning, NBT-NS Poisoning, NetBIOS, EternalBlue, MS17-010]
standards: [MS17-010]
ports_protocols: [MS-RPC/135, NetBIOS-NS/137, NetBIOS-DGM/138, NetBIOS-SSN/139, SMB/445, LLMNR/5355]
date: 2026-12-13
---

# 🧠 Avvelenamento LLMNR/NBT-NS e Sfruttamento SMB

## 📖 Definizione e Principio di Funzionamento

In ambiente Windows, quando il DNS non risolve un nome, i client ricorrono a protocolli locali di fallback: **LLMNR** (*Link-Local Multicast Name Resolution*, UDP 5355) e **NetBIOS** (NetBIOS-NS UDP 137, NetBIOS-DGM UDP 138, NetBIOS-SSN TCP 139). La sicurezza varia anche tra **Workgroup** (rete peer-to-peer fino a 10 host, spesso con nome `WORKGROUP` e password deboli) e **Dominio** (gestito centralmente da un Domain Controller).

## ⚙️ Anatomia Tecnica e Meccanismo

### Avvelenamento LLMNR e NBT-NS
1. Un client invia una query broadcast/multicast su UDP 5355 o UDP 137.
2. L'attaccante (tramite `[[responder]]`) risponde fingendosi la fonte autorevole.
3. La vittima tenta l'autenticazione verso l'attaccante inviando username e **hash NTLMv2**, che vengono catturati per il cracking offline.

### Sfruttamento SMB (TCP 445) ed EternalBlue
Il protocollo **SMB** (*Server Message Block*) è stato storicamente colpito da vulnerabilità critiche, tra cui **EternalBlue (MS17-010)** (sottratto alla NSA dagli Shadow Brokers e usato in *WannaCry* e *Nyetya*), che consente l'esecuzione remota di codice (RCE) non autenticata con privilegi elevati.

## ⚔️ Vettori di Attacco e Varianti

- **LLMNR/NBT-NS Poisoning:** Eseguito con `[[responder]]`, `NBNSpoof`, `[[msfconsole]]` o `Pupy` (RAT multipiattaforma Python).
- **EternalBlue (MS17-010):** Sfruttabile tramite `[[msfconsole]]` (`exploit/windows/smb/ms17_010_eternalblue`) o PoC censiti con `[[searchsploit]]`.

## 💥 Impatto e Exploit Chaining

- **Impatto diretto:** Cattura di hash NTLMv2, accesso non autenticato con privilegi `SYSTEM` (RCE).
- **Concatenamento:** Gli hash o l'accesso iniziale alimentano attacchi di [[attacchi-active-directory-e-kerberos]].

## 🛡️ Hardening, Mitigazione e Rilevamento

- **Prevenzione / Hardening:** Disattivare LLMNR e NetBIOS tramite GPO; applicare le patch MS17-010 e disabilitare **SMBv1**.
- **Rilevamento (Detection):** Verificare la chiave di registro `HKLM\Software\Policies\Microsoft\Windows NT\DNSClient` → DWORD `EnableMulticast = 0` per confermare la disabilitazione di LLMNR.

## 🔗 Collegamenti

- **Strumenti e Comandi:** [[responder]] · [[msfconsole]] · [[searchsploit]] · [[nmap]]
- **Concetti correlati:** [[attacchi-active-directory-e-kerberos]] · [[enumerazione-e-scansione-porte]]
- **Playbook:** N/D
