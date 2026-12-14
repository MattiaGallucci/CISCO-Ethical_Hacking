---
tags: [theory, cybersec, wireless-rf]
aliases: [IoT, IIoT, ICS, SCADA, PLC, BLE, IPMI, BMC, Fog Computing]
standards: [Modbus, S7comm, DNP3, Zigbee, BLE, IPMI]
ports_protocols: [BLE, Zigbee, Z-Wave, LoRaWAN, Modbus/502, S7comm/102, IPMI/623]
date: 2026-12-14
---

# 🧠 Sicurezza IoT, ICS/SCADA, BLE e IPMI

## 📖 Definizione e Principio di Funzionamento

L'ecosistema **IoT / IIoT** si articola su tre livelli: endpoint fisici (**oggetti**), strato intermedio (**Fog Computing**: gateway, router, nodi edge) e **Cloud Computing**. Include sistemi critici **ICS/SCADA** e **PLC** che utilizzano protocolli come Wi-Fi, Bluetooth/BLE, Zigbee, Z-Wave, LoRaWAN, Insteon, **Modbus**, **Siemens S7comm** e **DNP3**.

## ⚔️ Vettori di Attacco e Varianti

1. **Vulnerabilità IoT Ricorrenti:** Credenziali predefinite o vuote (individuabili su `[[shodan]]` nella categoria ICS), comunicazioni in chiaro per vincoli hardware, firmware obsoleti privi di aggiornamenti firmati, SQLi e log di debug prolissi.
2. **Mancata Sanificazione nei Protocolli Industriali:** Pacchetti malformati su Modbus, S7comm, DNP3 o Zigbee possono causare DoS o RCE sui controllori.
3. **Bluetooth Low Energy (BLE):** L'accoppiamento avviene in 3 fasi (*Pairing Feature Exchange*, *Short-Term Key Generation*, *Transport-Specific Key Distribution*), ma molti produttori non abilitano **AES** a livello applicativo. Gli attaccanti intercettano *BLE advertisements* (es. con *Ubertooth One* [greatscottgadgets.com/ubertoothone/](https://greatscottgadgets.com/ubertoothone/)) per clonare dispositivi o eseguire attacchi MITM (`[[gattacker]]`, `[[btlejuice]]`).
4. **IPMI e BMC (*Out-of-Band Management*):** L'architettura IPMI comprende il **BMC** (*Baseboard Management Controller*), controller satellite e il bus **IPMB**. La compromissione di un BMC esposto equivale all'accesso fisico al server, permettendo di installare firmware/malware persistenti a livello hardware eludendo OS e hypervisor.

## 🛡️ Hardening, Mitigazione e Rilevamento

- **Prevenzione / Hardening:** Cambiare tutte le credenziali di default, non esporre mai sistemi ICS/SCADA o interfacce IPMI/BMC su Internet, segmentare le reti OT/IoT e abilitare cifratura applicativa AES su BLE.

## 🔗 Collegamenti

- **Strumenti e Comandi:** [[gattacker]] · [[btlejuice]] · [[shodan]]
- **Concetti correlati:** [[sicurezza-wireless-wep-wpa-e-rf]]
- **Playbook:** N/D
