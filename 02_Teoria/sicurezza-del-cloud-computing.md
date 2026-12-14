---
tags: [theory, cybersec, web-appsec]
aliases: [Cloud Security, NIST SP 800-145, IMDS, Account Takeover, ATO, Direct-to-Origin, Side-Channel]
standards: [NIST SP 800-145, NIST SP 500-292]
ports_protocols: [HTTP/80, HTTPS/443]
date: 2026-12-14
---

# 🧠 Sicurezza del Cloud Computing

## 📖 Definizione e Principio di Funzionamento

La migrazione al cloud (da **CapEx** a **OpEx**) è definita dal **NIST SP 800-145** tramite cinque caratteristiche essenziali (*on-demand self-service*, *broad network access*, *resource pooling*, *rapid elasticity*, *measured service*), quattro modelli di implementazione (**Pubblico**, **Privato**, **Comunitario**, **Ibrido**) e tre modelli di servizio (**IaaS**, **PaaS**, **SaaS**, descritti anche in **NIST SP 500-292**).

## ⚔️ Vettori di Attacco e Varianti

1. **Credential Harvesting, SSO & ATO (*Account Takeover*):** Phishing su portali cloud (Office 365, Gmail), proxy inversi per bypassare MFA (*Session Hijacking*), falsi Identity Provider (IdP) SSO e **consent phishing** tramite app OAuth/SAML/OpenID Connect. IoC di ATO: geolocalizzazione anomala, picchi di login falliti, phishing laterale interno, download/condivisioni anomale.
2. **Metadata Service Attacks (IMDS / SSRF):** Abuso dell'endpoint locale (es. `https://xxxx/latest/meta-data/iam/security-credentials/IAM_USER_ROLE_HERE`) per estrarre `AccessKeyID`, `SecretAccessKey`, `Token` o *user data* (automatizzabile con `[[nimbostratus]]`).
3. **Misconfigurations (IAM, SAML, Object Storage):** Replay o manipolazione di asserzioni SAML, permessi di default errati, bucket **AWS S3** esposti pubblicamente ([h4cker cloud_resources](https://github.com/The-Art-of-Hacking/h4cker/tree/master/cloud_resources)).
4. **DoS / Direct-to-Origin (D2O):** Individuazione dell'IP reale dietro **CDN** o proxy per dirigere il traffico malevolo direttamente sull'origin.
5. **Cloud Malware Injection & Side-Channel:** Inserimento di moduli malevoli nell'orchestrazione cloud; violazione dell'isolamento multi-tenant (*co-residency*) tramite vulnerabilità hardware **Spectre** e **Meltdown** ([spectreattack.com](https://spectreattack.com)).

## 🛡️ Hardening, Mitigazione e Rilevamento

- **Prevenzione / Hardening:** Adottare IMDSv2, applicare il principio del minimo privilegio IAM, invalidare i token SAML già usati, chiudere i bucket S3 pubblici, proteggere l'IP origin dietro CDN e applicare patch hypervisor contro Spectre/Meltdown. Analizzare le risorse IaC/API tramite **SDK**, **AWS CDK** ([docs.aws.amazon.com/cdk/latest/guide/getting_started.html](https://docs.aws.amazon.com/cdk/latest/guide/getting_started.html)) e specifiche OpenAPI.

## 🔗 Collegamenti

- **Strumenti e Comandi:** [[nimbostratus]] · [[burp-suite]] · [[shodan]]
- **Concetti correlati:** [[sicurezza-virtualizzazione-container-e-kubernetes]] · [[tipologie-e-prospettive-di-penetration-test]]
- **Playbook:** N/D
