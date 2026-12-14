---
tags: [tool, cybersec, wireless-rf]
aliases: []
ports_protocols: [RFID LF/125kHz, RFID HF/13.56MHz]
privileges: "user | root/sudo"
opsec_noise: "Silenzioso (lettura di prossimità) / Fisico"
date: 2026-12-13
---

# 🛠️ proxmark3

## 📖 Descrizione e Funzionamento

**Proxmark3** ([proxmark.com](https://proxmark.com)) è uno strumento hardware/software portatile avanzato per l'analisi, la lettura silenziosa e la clonazione di tag **RFID** (bassa frequenza LF 120-140 kHz e alta frequenza HF 13,56 MHz), utilizzato nei test di sicurezza fisica su badge di accesso aziendali.

## 💻 Sintassi Base / Avvio

```bash
N/D negli appunti
```

## 🚩 Opzioni, Flag e Moduli Principali

- `N/D negli appunti`

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Lettura silenziosa e clonazione di badge RFID

- **Obiettivo:** Acquisire i dati di un badge avvicinandosi alla vittima e creare un tag duplicato per accedere ad aree protette.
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

- **Privilegi e Requisiti:** Richiede hardware fisico Proxmark3 e prossimità fisica al badge target.
- **Limiti e Falsi Positivi:** La portata varia da < 90 cm (LF) a 90 cm - 3 m (HF).

## 🛡️ Rilevamento e Difesa (Blue Team)

- Utilizzare custodie schermate (RFID-blocking) per i badge, adottare smartcard crittografiche sicure e combinare il badge con autenticazione biometrica/PIN (MFA).

## 🔗 Argomenti Correlati

- **Teoria:** [[sicurezza-wireless-wep-wpa-e-rf]] · [[sicurezza-fisica-e-controllo-accessi]]
- **Tool correlati:** N/D
- **Playbook:** N/D
