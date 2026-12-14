---
tags: [theory, cybersec, sistema-rete]
aliases: [VM Escape, Hyperjacking, Container Breakout, Docker, Kubernetes, Supply Chain]
standards: [CIS Benchmarks]
ports_protocols: [HTTPS/6443]
date: 2026-12-14
---

# 🧠 Sicurezza della Virtualizzazione, Container e Kubernetes

## 📖 Definizione e Principio di Funzionamento

La virtualizzazione isola le macchine virtuali tramite un **hypervisor (VMM)** di **Tipo 1 (Bare-Metal)** (VMware ESXi, Proxmox VE, Xen, Hyper-V) o **Tipo 2 (Hosted)** (VirtualBox, VMware Workstation). I container (Docker, Rocket, LXC, containerd) e gli orchestratori (**Kubernetes**) condividono invece il kernel dell'host, richiedendo un hardening multilivello.

## ⚔️ Vettori di Attacco e Varianti

1. **VM Escape:** Codice malevolo eseguito in una VM guest evade dall'isolamento accedendo direttamente all'hypervisor o alle altre VM co-residenti.
2. **Hyperjacking:** Installazione stealth di un hypervisor contraffatto al di sotto (sub-virtualizzazione) o al di sopra dell'hypervisor legittimo per assumerne il controllo totale.
3. **Supply Chain (VM Marketplace & Docker Hub):** Caricamento di immagini VM/container compromesse con backdoor o tramite **typosquatting** su **Docker Hub** ([hub.docker.com](https://hub.docker.com)), VMware Marketplace e AWS Marketplace.
4. **Container Breakout da Privilegi Root:** Eseguire container con privilegi di `root` sull'host riduce l'isolamento dei namespace, trasformando bug applicativi in vettori di *container breakout*.
5. **Esposizione Demoni Docker / API Kubernetes:** Demoni Docker o API server Kubernetes esposti senza autenticazione (individuabili via `[[shodan]]` o `[[kube-hunter]]`).

## 🛡️ Hardening, Mitigazione e Rilevamento

- **Hardening:** Applicare i **CIS Benchmarks** per Docker e Kubernetes ([cisecurity.org/cis-benchmarks](https://www.cisecurity.org/cis-benchmarks)) e verificarli con `[[kube-bench]]`; non eseguire container come `root`.
- **Scansione Immagini & Runtime:** Scansionare le immagini prima del deploy con `[[grype]]`, `[[clair]]` e `[[dagda]]` (ClamAV); monitorare le syscall a runtime con `[[falco]]`.

## 🔗 Collegamenti

- **Strumenti e Comandi:** [[grype]] · [[clair]] · [[dagda]] · [[kube-bench]] · [[kube-hunter]] · [[falco]] · [[shodan]]
- **Concetti correlati:** [[sicurezza-del-cloud-computing]] · [[ambienti-di-laboratorio-e-virtualizzazione]]
- **Playbook:** N/D
