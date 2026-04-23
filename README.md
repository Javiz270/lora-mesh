# 📡 LoRa Mesh Network — Private Off-Grid Communications

> Encrypted, infrastructure-free mesh communication network using Heltec LoRa32 V3 nodes and Meshtastic firmware. No internet, no central server, no single point of failure.

---

## Overview

This project documents the design and deployment of a small private mesh network for encrypted text communication, built on LoRa radio technology operating at **915 MHz** (the designated band for México).

The network is designed to function completely **off-grid** — no WiFi, no cellular, no internet required. Each node acts as both a client and a repeater, extending the network's range automatically.

**Target network size:** 3–4 nodes
**Use case:** Private, encrypted text messaging between trusted collaborators
**Status:** 🟡 Hardware in transit — planning & research phase

---

## Hardware

| Component | Details |
|-----------|---------|
| Board | Heltec LoRa32 V3 |
| LoRa Chip | SX1262 |
| Frequency | 915 MHz (MX/US band) |
| Display | 0.96" OLED (integrated) |
| Connectivity | LoRa + WiFi + Bluetooth |
| Source | AliExpress |

---

## Software Stack

| Layer | Technology |
|-------|-----------|
| Firmware | Meshtastic |
| Client (mobile) | Meshtastic App (Android/iOS) |
| Client (desktop) | Meshtastic Web / Python CLI |
| Protocol | Meshtastic Mesh Protocol over LoRa |

---

## Architecture

```
[Node A] ←——— LoRa 915MHz ———→ [Node B]
    ↕                               ↕
  (mesh)                          (mesh)
    ↕                               ↕
[Node C] ←——— LoRa 915MHz ———→ [Node D]

Each node = Heltec LoRa32 V3 running Meshtastic
No internet required — fully distributed mesh
```

---

## Why Meshtastic?

| Feature | Detail |
|---------|--------|
| Encryption | AES-256 end-to-end by default |
| Topology | Mesh — every node repeats signal |
| Range | 2–15 km per hop (open terrain) |
| Power | Runs on battery / solar capable |
| Protocol | Open source, auditable |
| Infrastructure | Zero — completely self-contained |

---

## Why This Matters (Security Perspective)

From a cybersecurity standpoint, this project explores:

- **Decentralized communication** — no central server to compromise or surveil
- **End-to-end encryption** — messages are encrypted at the node level
- **Resilient topology** — mesh networks have no single point of failure
- **RF security** — understanding radio frequency communication layers
- **Off-grid threat modeling** — communication when traditional infrastructure is unavailable or untrusted

---

## Planned Phases

### Phase 1 — Single Node Setup
- [ ] Flash Meshtastic firmware on Heltec LoRa32 V3
- [ ] Configure device via Meshtastic app (Bluetooth pairing)
- [ ] Verify OLED display output
- [ ] Test basic send/receive between 2 nodes

### Phase 2 — Small Network
- [ ] Deploy 3–4 nodes
- [ ] Configure private channel with shared encryption key
- [ ] Map coverage area (Aguascalientes urban/suburban)
- [ ] Document real-world range per hop

### Phase 3 — Documentation & Analysis
- [ ] Range tests with results
- [ ] Power consumption measurements
- [ ] Network topology diagrams from real deployment
- [ ] Security analysis of the Meshtastic protocol

---

## Frequency & Regulation

Operating at **915 MHz** — the ISM band designated for unlicensed use in México (consistent with US/Canada). Meshtastic's default channel configuration for this region is pre-set in firmware.

---

## What I'm Learning

- LoRa radio fundamentals (spread spectrum, chirp modulation, link budget)
- Mesh network topology and routing
- Embedded firmware flashing and configuration
- RF propagation in urban environments
- Decentralized, encrypted communication protocols

---

## Related Projects

- [S.A.R.A.](../sara) — IoT access control system (ESP32 + NFC)
- [furis-homelab](../furis-homelab) — Self-hosted infrastructure on Debian

---

*Hardware arriving soon — this README will be updated with real deployment results, range tests, and network diagrams.*
