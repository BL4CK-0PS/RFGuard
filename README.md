# RFGuard — Secure Offline RF Messenger

Long-range, fully offline, secure messaging system using HackRF One and Flipper Zero for defence-style scenarios where normal networks are unavailable or jammed.

## Features

- **Encrypted messaging** — AES-256-GCM encrypted text and small file transfer
- **Long-range RF transmission** — HackRF One TX/RX over kilometers
- **Portable receiver** — Flipper Zero Sub-GHz reception
- **Real-time dashboard** — Message composer, spectrum/waterfall view, live transmission status
- **AI signal intelligence** — Signal quality prediction, jamming detection, anomaly detection
- **RF Intrusion Detection System** — Replay/spoofing/injection detection with real-time alerting
- **Secure key exchange** — ECDH key agreement with anti-replay protection

## Architecture

```
                     +---------------------+
                     |   User Interface    |
                     |   (Fullstack Web)   |
                     +----------+----------+
                                |
                                | (REST API / WebSocket)
                                v
                     +---------------------+
                     |     Backend Core    |
                     |     (FastAPI)       |
                     +----------+----------+
                                |
          +---------------------+---------------------+
          |                                           |
          v                                           v
+-------------------+                       +---------------------+
|   Crypto & Key    |                       |   AI Engine         |
|   Management      |                       | (Signal Analysis,   |
| (Member 2)        |                       |  Jamming Detection) |
+-------------------+                       +---------------------+
          |                                           |
          +---------------------+---------------------+
                                |
                                v
                     +---------------------+
                     |   RF Communication  |
                     |   Layer (Member 1)  |
                     +----------+----------+
                                |
               +----------------+-----------------+
               |                                  |
               v                                  v
       +---------------+                 +-----------------+
       |   HackRF One  |                 |  Flipper Zero   |
       | (Main TX/RX)  |                 | (Portable Node) |
       +---------------+                 +-----------------+
                                |
                                v
                     +---------------------+
                     |   Security & IDS    |
                     |   Layer (Member 3)  |
                     | (Anomaly Detection, |
                     |  Replay Protection, |
                     |  Threat Logging)    |
                     +---------------------+
```

### Data Flow

1. **User** types message on **Web Dashboard** (Member 1)
2. **Backend** receives message → **Crypto Layer** (Member 2) encrypts it
3. Encrypted packet → **RF Layer** (Member 1) → transmitted via **HackRF**
4. **Receiver** (HackRF or Flipper) picks up signal → **RF Layer** decodes raw data
5. **IDS Layer** (Member 3) analyzes signal for anomalies/jamming/spoofing
6. **AI Engine** (Member 2) evaluates signal quality & decides actions
7. If valid → decrypt → display on dashboard

## Tech Stack

| Component      | Technology                                          |
| -------------- | --------------------------------------------------- |
| Frontend       | React / Next.js, Tailwind CSS, Chart.js, Socket.io  |
| Backend        | Python FastAPI or Node.js + Express                 |
| RF Hardware    | HackRF One, Flipper Zero                            |
| RF Libraries   | GNU Radio, Python `hackrf`, hackrf_tools            |
| Protocol       | Custom binary packet (header + payload + CRC)       |
| Cryptography   | `cryptography` / libsodium (PyNaCl), ECDH key exchange |
| AI/ML          | scikit-learn, TensorFlow Lite, NumPy, SciPy         |
| IDS            | Custom Python rules engine, Isolation Forest, One-Class SVM |
| Real-time      | WebSockets / Socket.io                              |

## Team

| Member     | Role                                    | Domain                     |
| ---------- | --------------------------------------- | -------------------------- |
| **IR0k**   | Fullstack + Hardware + Protocol Lead    | Web UI, HackRF, Flipper    |
| **Shreyanth** | AI + Crypto Lead                     | Encryption, Signal AI      |
| **Oreo**   | Security + IDS Lead                     | RF IDS, Anomaly Detection  |

## Getting Started

### Prerequisites

- HackRF One with drivers installed
- Python 3.10+
- Node.js 18+
- GNU Radio (optional, for advanced signal work)

### Hardware Setup

```bash
# Verify HackRF is detected
hackrf_info
```

### Backend

```bash
cd backend
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

### Packet Protocol

```
┌─────────┬──────────┬──────────┬──────────────┬──────────────┬──────┐
│ Sync    │ Src ID   │ Dest ID  │ Seq Number   │ Encrypted    │ CRC  │
│ Word    │ (1 byte) │ (1 byte) │ (2 bytes)     │ Payload      │(2 B) │
│ (2 B)   │          │          │              │ (variable)   │      │
└─────────┴──────────┴──────────┴──────────────┴──────────────┴──────┘
```

## MVP Scope (48-Hour Hackathon)

### Day 1
- Basic RF send/receive text using HackRF
- Simple encryption (AES-256-GCM)
- Basic web interface

### Day 2
- Full encryption + ECDH key exchange
- AI signal quality analysis + jamming detection
- IDS rules engine + real-time alerts
- Polished dashboard + live demo

## Development Roadmap

| Phase | Focus                          |
| ----- | ------------------------------ |
| 1     | Hardware setup + basic TX/RX   |
| 2     | Custom protocol + send/receive |
| 3     | Fullstack dashboard            |
| 4     | Encryption + AI + IDS          |
| 5     | Integration + testing          |
| 6     | Polish + demo preparation      |
