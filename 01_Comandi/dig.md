---
tags: [tool, cybersec, ricognizione-osint]
aliases: [Domain Information Groper]
ports_protocols: [DNS/53]
privileges: "user"
opsec_noise: "Passivo (interrogazione DNS standard)"
date: 2026-12-13
---

# 🛠️ dig

## 📖 Descrizione e Funzionamento

**Dig** (*Domain Information Groper*) è un'utility a riga di comando Linux per l'interrogazione manuale dei server DNS. Restituisce dettagli strutturati sulla risoluzione dei nomi, sui record restituiti, sul server DNS interrogato e sui tempi di risposta.

## 💻 Sintassi Base / Avvio

```bash
dig <dominio> [tipo_record]
```

## 🚩 Opzioni, Flag e Moduli Principali

- `<dominio>` → **Target:** Nome di dominio da risolvere (default: record `A`).
- `mx` → **Record Mail Exchanger:** Interroga specificamente i server di posta elettronica del dominio.

## 🚀 Utilizzi Pratici e Analisi Output

### 1. Risoluzione record A (IPv4) di un dominio

- **Obiettivo:** Isolare gli indirizzi IPv4 associati a un dominio.
- **Comando:**
  ```bash
  dig example.org
  ```
- **Output di esempio e lettura:**
  ```text
  ;; QUESTION SECTION:
  ;example.org.                IN     A

  ;; ANSWER SECTION:
  example.org.               172     IN       A       185.199.110.153
  example.org.               172     IN       A       185.199.111.153

  ;; Query time: 72 msec
  ;; SERVER: 208.67.222.222#53(208.67.222.222)
  ```
  > **Analisi:** La `ANSWER SECTION` mostra gli IP associati al record `A` e il TTL (172 secondi); `SERVER` indica il resolver utilizzato.

### 2. Estrazione dei record MX (Mail Exchanger)

- **Obiettivo:** Identificare i server di posta elettronica responsabili dello scambio email del dominio.
- **Comando:**
  ```bash
  dig example.org mx
  ```
- **Output di esempio e lettura:**
  ```text
  ;; ANSWER SECTION:
  example.org.   77      IN      MX       1  aspmx.l.google.com.
  example.org.   77      IN      MX       5  alt1.aspmx.l.google.com.
  ```
  > **Analisi:** I numeri (1, 5) indicano la priorità dei server MX (valore minore = priorità maggiore).

## ⚠️ Note Operative, Limiti e Falsi Positivi

- **Privilegi e Requisiti:** Utente standard.
- **Limiti e Falsi Positivi:** Mostra solo i record pubblici restituiti dal resolver interrogato.

## 🛡️ Rilevamento e Difesa (Blue Team)

- Separare il DNS pubblico da quello interno (*Split-Horizon DNS*) per evitare di esporre record interni.

## 🔗 Argomenti Correlati

- **Teoria:** [[ricognizione-attiva-e-passiva]]
- **Tool correlati:** [[dnsrecon]] · [[host]] · [[whois]]
- **Playbook:** [[ricognizione-passiva-osint-dominio]]
