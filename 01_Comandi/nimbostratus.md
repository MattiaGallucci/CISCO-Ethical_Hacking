---
tags: [tool, cybersec, web-appsec]
aliases: []
ports_protocols: [HTTP/80, HTTPS/443]
privileges: "user"
opsec_noise: "Medio (interroga endpoint di metadati cloud / IMDS)"
date: 2026-12-14
---

# 🛠️ nimbostratus

## 📖 Descrizione e Funzionamento

**nimbostratus** ([github.com/andresriancho/nimbostratus](https://github.com/andresriancho/nimbostratus)) è uno strumento open-source progettato per automatizzare l'individuazione e la mappatura delle vulnerabilità associate ai **servizi di metadati** delle istanze cloud (es. **IMDS** in AWS) al fine di estrarre credenziali temporanee IAM (`AccessKeyID`, `SecretAccessKey`, `Token`) o script di avvio (*user data*).

## 💻 Sintassi Base / Avvio

```bash
N/D negli appunti
```

## 🚩 Opzioni, Flag e Moduli Principali

- `N/D negli appunti`

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Mappatura ed estrazione credenziali dal servizio di metadati cloud

- **Obiettivo:** Verificare l'esposizione dell'endpoint IMDS (es. tramite SSRF) ed estrarre token IAM temporanei.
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

- **Privilegi e Requisiti:** Richiede accesso all'istanza cloud o una vulnerabilità SSRF che consenta di interrogare l'endpoint locale dei metadati.
- **Limiti e Falsi Positivi:** Mitigato dall'adozione di IMDSv2 (richiede token di sessione PUT) e dal principio del minimo privilegio sui ruoli IAM.

## 🛡️ Rilevamento e Difesa (Blue Team)

- Abilitare IMDSv2, limitare i permessi dei ruoli IAM associati alle istanze e monitorare richieste anomale verso `169.254.169.254`.

## 🔗 Argomenti Correlati

- **Teoria:** [[sicurezza-del-cloud-computing]]
- **Tool correlati:** [[burp-suite]]
- **Playbook:** N/D
