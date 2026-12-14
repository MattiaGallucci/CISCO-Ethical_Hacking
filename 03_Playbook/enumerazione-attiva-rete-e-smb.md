---
tags: [playbook, cybersec, network-scanning]
prerequisites: [Accesso di rete al perimetro target, Autorizzazione RoE, Privilegi root/sudo per raw socket]
date: 2026-12-13
---

# 🎯 Enumerazione Attiva di Rete e Servizi SMB/Web

## 📋 Obiettivo e Prerequisiti
- **Scopo:** Individuare gli host attivi, mappare le porte TCP/UDP aperte ed enumerare utenti, gruppi, condivisioni SMB e directory web esposte.
- **Prerequisiti:** Rete target inclusa nell'*Allow-list*; privilegi `sudo` per scansioni `SYN`/`UDP`.

## 🔄 Flusso Operativo Passo-Passo

### Fase 1: Host Discovery
* **Strumento:** [[nmap]]
* **Azione:**
  ```bash
  sudo nmap -sn <subnet_CIDR>
  ```
* **Risultato atteso:** Elenco degli host attivi nella sottorete target.

### Fase 2: Port Scanning TCP e UDP
* **Strumento:** [[nmap]]
* **Azione:**
  ```bash
  sudo nmap -sS <host>
  sudo nmap -sU -p 53 <host>
  ```
* **Risultato atteso:** Mappa delle porte aperte (es. 22/SSH, 80/HTTP, 139/445 SMB, 3306/MySQL).

### Fase 3: Enumerazione SMB e Samba
* **Strumento:** [[nmap]] · [[enum4linux-ng]] · [[enum4linux]] · [[smbclient]]
* **Azione:**
  ```bash
  nmap --script smb-enum-users.nse,smb-enum-shares.nse -p 445 <host>
  ./enum4linux-ng.py -As <host>
  smbclient -L //<host>
  ```
* **Risultato atteso:** Estrazione di utenti, gruppi (RID), condivisioni accessibili (es. *Null Session*) e policy delle password.

### Fase 4: Enumerazione Applicazioni Web
* **Strumento:** [[nmap]] · [[nikto]]
* **Azione:**
  ```bash
  nmap -sV --script=http-enum -p 80 <host>
  ```
* **Risultato atteso:** Identificazione della versione del web server e di directory/pannelli amministrativi esposti (es. `/admin/`).

## 🔗 Riferimenti

- **Tool utilizzati:** [[nmap]] · [[enum4linux-ng]] · [[enum4linux]] · [[smbclient]] · [[nikto]]
- **Teoria sottostante:** [[enumerazione-e-scansione-porte]] · [[scansione-vulnerabilita-e-validazione]]
