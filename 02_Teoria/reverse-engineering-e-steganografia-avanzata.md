---
tags: [theory, cybersec, exploitation, post-exploitation]
aliases: [Reverse Engineering, Disassemblatori, Decompilatori, Debugger, Steganografia]
standards: []
ports_protocols: []
date: 2026-12-14
---

# 🧠 Reverse Engineering e Steganografia Avanzata

## 📖 Definizione e Principio di Funzionamento

Il **Reverse Engineering** analizza codice compilato privo di sorgente tramite tre categorie di strumenti:
- **Disassemblatori:** Convertono codice macchina binario in Assembly.
- **Decompilatori:** Ricostruiscono una rappresentazione ad alto livello (es. pseudocodice C).
- **Debugger (`[[gdb]]`):** Esecuzione controllata in runtime con *breakpoint*, ispezione registri CPU, memoria e crash.

## ⚙️ Anatomia Tecnica e Meccanismo (Steganografia Multimediale)

Oltre a `[[steghide]]`, l'occultamento di dati utilizza diverse tecniche:
- **Immagini & Watermarking:** **OpenStego** ([openstego.com](https://www.openstego.com)) per *data hiding* su BMP/PNG e watermarking digitale.
- **Testo (Whitespace):** `[[snow]]` inserisce spazi e tabulazioni invisibili a fine riga in file ASCII.
- **Audio / Spettrogramma:** **Coagula** converte immagini in frequenze sinusoidali audio; **Sonic Visualiser** ([sonicvisualiser.org](https://www.sonicvisualiser.org)) ispeziona lo spettrogramma per ricostruire visivamente il messaggio.
- **Ricerca Inversa:** **TinEye** ([tineye.com](https://tineye.com)) individua l'immagine originale (*carrier*) per confrontarla con il file sospetto.

## 🔗 Collegamenti

- **Strumenti e Comandi:** [[gdb]] · [[steghide]] · [[snow]]
- **Concetti correlati:** [[post-sfruttamento-persistenza-e-pivoting]]
- **Playbook:** [[steganografia-ed-esfiltrazione-con-steghide]]
