# RFGuard — Architecture Document

## 1. System Overview

RFGuard is a long-range, fully offline, secure messaging system composed of four logical layers: **Frontend**, **Backend Core**, **RF Communication**, and **Security/Intelligence**. Each layer maps to a team member's ownership domain.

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

---

## 2. Layer Architecture

### 2.1 Frontend Layer (Member 1)

| Component          | Description                                      |
| ------------------ | ------------------------------------------------ |
| Message Composer   | Text input, file attachment, send button         |
| Chat History       | Scrollable message log with status indicators    |
| Spectrum Viewer    | Real-time waterfall/FFT plot from HackRF data    |
| Signal Strength    | RSSI indicator on received signals               |
| Security Alerts    | IDS event feed (replay, anomaly, jamming alerts) |
| Connection Status  | TX/RX state, hardware connectivity               |

**Tech:** React/Next.js, Tailwind CSS, Chart.js, Socket.io client

### 2.2 Backend Core (Member 1)

Orchestrates all subsystems. Exposes REST endpoints for the frontend and manages WebSocket connections for real-time data.

| Endpoint                | Method | Description                      |
| ----------------------- | ------ | -------------------------------- |
| `/api/message/send`     | POST   | Encrypt and transmit a message   |
| `/api/message/receive`  | GET    | Fetch received messages          |
| `/api/spectrum/stream`  | WS     | Live spectrum data stream        |
| `/api/status`           | GET    | Hardware and system status       |
| `/api/alerts`           | GET    | IDS alert history                |
| `/api/alerts/stream`    | WS     | Real-time IDS alert feed         |
| `/api/key/exchange`     | POST   | Initiate ECDH key exchange       |

### 2.3 Crypto & Key Management (Member 2)

```
+-------------------+
|   Plaintext       |
+--------+----------+
         |
         v
+--------+----------+
|   AES-256-GCM     |
|   Encrypt         |
+--------+----------+
         |
         v
+--------+----------+
|   Sequence Num    |
|   + Timestamp     |
+--------+----------+
         |
         v
+--------+----------+
|   Encrypted       |
|   Payload Out     |
+-------------------+
```

**Key Exchange Protocol:**

1. Both parties generate ECDH key pairs
2. Public keys are exchanged via RF (pre-shared or out-of-band)
3. Shared secret derived via ECDH
4. AES-256-GCM session key derived from shared secret via HKDF
5. Each message assigned unique sequence number + timestamp for anti-replay

### 2.4 AI Engine (Member 2)

| Model                  | Input                    | Output                |
| ---------------------- | ------------------------ | --------------------- |
| Signal Quality         | IQ samples, SNR, RSSI    | Success probability   |
| Jamming Detection      | Power spectral density   | Jamming likelihood    |
| Anomaly Detection      | Packet features          | Anomaly score         |
| Smart Retransmission   | Signal quality + history | Retransmit decision   |

All models designed to run on CPU in real-time (scikit-learn / TensorFlow Lite).

### 2.5 RF Communication Layer (Member 1)

**Hardware:**

- **HackRF One** — primary SDR for TX/RX (1 MHz — 6 GHz)
- **Flipper Zero** — portable Sub-GHz receiver for field use

**Frequency:** 433 MHz ISM band (configurable)

**Modulation:** GMSK (Gaussian Minimum Shift Keying)

### 2.6 Security & IDS Layer (Member 3)

**Detection Capabilities:**

| Detection        | Method                          |
| ---------------- | ------------------------------- |
| Replay Attack    | Sequence number + timestamp window |
| Malformed Packet | CRC validation + field bounds   |
| Spoofing         | Source ID vs signal fingerprint |
| Jamming          | Power anomaly + AI signal       |
| Unusual Pattern  | Isolation Forest / One-Class SVM |

**Logging:** Structured JSON logs with digital signatures for tamper resistance.

---

## 3. Packet Protocol Specification

### 3.1 Binary Packet Format

```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|        Sync Word (0xACED)      |  Version     |  Packet Type  |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|  Source ID    |   Dest ID     |      Sequence Number          |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|          Timestamp (seconds since epoch)                      |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|   Payload Length               |                               |
+-+-+-+-+-+-+-+-+-+-+-+-+        +                               +
|                                                               |
+                     Encrypted Payload                          +
|                                                               |
+                               +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                               |           CRC-16              |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

### 3.2 Header Fields

| Field            | Size     | Description                              |
| ---------------- | -------- | ---------------------------------------- |
| Sync Word        | 2 bytes  | Frame delimiter (0xACED)                 |
| Version          | 4 bits   | Protocol version                         |
| Packet Type      | 4 bits   | 0x1: Data, 0x2: Key Exchange, 0x3: ACK   |
| Source ID        | 1 byte   | Sender identifier                        |
| Dest ID          | 1 byte   | Recipient identifier                     |
| Sequence Number  | 2 bytes  | Monotonic counter (anti-replay)          |
| Timestamp        | 4 bytes  | Unix epoch seconds                       |
| Payload Length   | 2 bytes  | Length of encrypted payload              |
| Encrypted Payload| variable | AES-256-GCM ciphertext + nonce + tag     |
| CRC-16           | 2 bytes  | CCITT CRC-16 over entire packet          |

---

## 4. Transmit Data Flow

```
User types message
       │
       ▼
Frontend POST /api/message/send
       │
       ▼
Backend receives plaintext
       │
       ▼
Crypto Layer encrypts (AES-256-GCM)
       │
       ▼
Packet assembled (header + ciphertext + CRC)
       │
       ▼
AI Engine evaluates channel (skip if busy/jammed)
       │
       ▼
RF Layer modulates (GMSK) and transmits via HackRF
       │
       ▼
IDS Layer logs transmission metadata
```

## 5. Receive Data Flow

```
HackRF samples IQ data
       │
       ▼
RF Layer demodulates and detects sync word
       │
       ▼
CRC validated → malformed packets discarded (IDS log)
       │
       ▼
IDS Layer analyzes packet (replay, spoofing, anomaly)
       │
       ▼
AI Engine evaluates signal quality
       │
       ▼
Crypto Layer decrypts payload
       │
       ▼
Backend stores message, pushes to frontend via WebSocket
       │
       ▼
Frontend displays message + delivery status
```

---

## 6. Security Architecture

### 6.1 Encryption

- **Algorithm:** AES-256-GCM (authenticated encryption)
- **Key Exchange:** ECDH (Curve25519) → HKDF → session key
- **Nonce:** 12 bytes, randomly generated per message
- **Tag:** 16 bytes GCM authentication tag

### 6.2 Anti-Replay

- 2-byte sequence number (monotonic, per-sender)
- 4-byte timestamp window (±30 seconds)
- Replayed packets logged and discarded by IDS

### 6.3 Integrity

- CRC-16 for bit-error detection at RF layer
- GCM authentication tag for cryptographic integrity

### 6.4 Threat Model

| Threat           | Mitigation                          |
| ---------------- | ----------------------------------- |
| Eavesdropping    | AES-256-GCM encryption              |
| Replay Attack    | Sequence number + timestamp window  |
| Spoofing         | Source ID + signal fingerprinting   |
| Jamming          | AI detection + frequency hopping    |
| Malformed Packet | CRC validation + IDS rules          |
| Man-in-the-Middle | ECDH key exchange + GCM auth      |

---

## 7. Deployment Architecture

### Development / Hackathon Setup

```
┌──────────────────────────────────────────┐
│              Single Machine               │
│                                           │
│  ┌─────────┐  ┌──────────┐  ┌─────────┐  │
│  │ Frontend │  │ Backend  │  │  IDS    │  │
│  │ :3000    │◄─│ :8000    │──│ Engine  │  │
│  └─────────┘  └────┬─────┘  └─────────┘  │
│                    │                      │
│  ┌─────────────────▼──────────────────┐   │
│  │       HackRF One (USB)             │   │
│  └────────────────────────────────────┘   │
└──────────────────────────────────────────┘
```

**Note:** Flipper Zero operates as an independent receiver node, not connected to the same machine.

### Component Diagram

```
 ┌──────────┐    REST/WS     ┌──────────┐
 │  React   │◄──────────────►│  FastAPI │
 │  UI      │                │  Server  │
 └──────────┘                └────┬─────┘
                                  │
              ┌───────────────────┼───────────────────┐
              │                   │                   │
       ┌──────▼──────┐    ┌──────▼──────┐    ┌───────▼──────┐
       │  Crypto     │    │  AI Engine  │    │  IDS Engine  │
       │  Module     │    │  (sklearn)  │    │  (Rules+ML)  │
       └──────┬──────┘    └──────┬──────┘    └──────┬───────┘
              │                  │                   │
              └──────────────────┼───────────────────┘
                                 │
                        ┌────────▼────────┐
                        │  RF Controller  │
                        │ (hackrf lib)    │
                        └────────┬────────┘
                                 │
                        ┌────────▼────────┐
                        │   HackRF One    │
                        └─────────────────┘
```

---

## 8. Interfaces & APIs

### 8.1 Frontend ↔ Backend (REST + WebSocket)

- REST for CRUD operations (send message, fetch history, status)
- WebSocket for real-time streams (spectrum, alerts, delivery ACKs)

### 8.2 Backend ↔ Crypto Module (Python)

```python
def encrypt(plaintext: bytes, key: bytes) -> bytes
def decrypt(ciphertext: bytes, key: bytes) -> bytes
def key_exchange(public_key: bytes) -> bytes
```

### 8.3 Backend ↔ AI Engine (Python)

```python
def analyze_signal(iq_samples: np.ndarray) -> dict
def detect_jamming(psd: np.ndarray) -> float
def should_retransmit(signal_quality: dict) -> bool
```

### 8.4 Backend ↔ IDS Engine (Python)

```python
def inspect_packet(packet: bytes, metadata: dict) -> list[Alert]
def log_alert(alert: Alert) -> None
```

### 8.5 Backend ↔ RF Layer (Python + C)

```python
def transmit(packet: bytes, frequency: float) -> bool
def receive(timeout: float) -> bytes | None
def get_spectrum() -> np.ndarray
```

---

## 9. Directory Structure

```
rfguard/
├── frontend/              # React/Next.js dashboard
│   ├── components/
│   │   ├── MessageComposer.tsx
│   │   ├── ChatHistory.tsx
│   │   ├── SpectrumViewer.tsx
│   │   ├── SignalStrength.tsx
│   │   ├── SecurityAlerts.tsx
│   │   └── ConnectionStatus.tsx
│   ├── pages/
│   ├── hooks/
│   ├── utils/
│   └── package.json
├── backend/               # FastAPI server
│   ├── main.py
│   ├── routes/
│   ├── crypto/            # Member 2
│   │   ├── encrypt.py
│   │   ├── key_exchange.py
│   │   └── utils.py
│   ├── ai/                # Member 2
│   │   ├── signal_quality.py
│   │   ├── jamming_detection.py
│   │   └── models/
│   ├── rf/                # Member 1
│   │   ├── hackrf_controller.py
│   │   ├── protocol.py
│   │   └── modulation.py
│   ├── ids/               # Member 3
│   │   ├── engine.py
│   │   ├── rules.py
│   │   ├── anomaly.py
│   │   └── logger.py
│   └── requirements.txt
├── flipper/               # Member 1
│   ├── subghz_receive.py
│   └── flipper_script.py
└── docs/
    ├── architecture.md
    └── ...
```
