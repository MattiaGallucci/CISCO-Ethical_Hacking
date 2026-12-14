---
tags: [tool, cybersec, web-appsec]
aliases: []
ports_protocols: []
privileges: "user (con Frida gadget) | root/jailbreak"
opsec_noise: "Medio (esplorazione runtime)"
date: 2026-12-14
---

# 🛠️ objection

## 📖 Descrizione e Funzionamento

**Objection** ([github.com/sensepost/objection](https://github.com/sensepost/objection)) è un toolkit di esplorazione runtime alimentato da `[[frida]]`. Permette di automatizzare il bypass del **certificate pinning (SSL Pinning)**, eseguire il bypass dell'autenticazione biometrica, ispezionare la memoria volatile, effettuare il dumping del portachiavi (*iOS Keychain*) e analizzare l'architettura dell'app senza ricompilazione.

## 💻 Sintassi Base / Avvio

```bash
N/D negli appunti
```

## 🚩 Opzioni, Flag e Moduli Principali

- `N/D negli appunti`

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Bypass SSL Pinning e autenticazione biometrica

- **Obiettivo:** Disabilitare il certificate pinning per intercettare il traffico con `[[burp-suite]]` o bypassare il blocco biometrico.
- **Comando:**
  ```bash
  N/D negli appunti
  ```
- **Output di esempio e lettura:**
  ```text
  N/D negli appunti
  ```
  > **Analisi:** N/D negli appunti

## ⚠️ Note Operative, Limiti e Falsi Positivi

- **Privilegi e Requisiti:** Richiede `[[frida]]` attivo sul dispositivo target.
- **Limiti e Falsi Positivi:** N/D

## 🛡️ Rilevamento e Difesa (Blue Team)

- Implementare controlli anti-Frida, offuscamento del codice e validazione rigorosa dell'autenticazione locale lato server.

## 🔗 Argomenti Correlati

- **Teoria:** [[sicurezza-dei-dispositivi-mobili]]
- **Tool correlati:** [[frida]] · [[burp-suite]] · [[needle]]
- **Playbook:** N/D
