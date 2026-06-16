# Attack Genome Specification

## Version

1.0

---

# Overview

An Attack Genome is a structured, versioned representation of attacker behavior during a cyber incident.

ChronicleX encodes incidents as genomes in the same way biological systems encode organisms using DNA sequences.

Instead of storing incidents as disconnected logs, alerts, and reports, ChronicleX stores them as ordered behavioral sequences derived from MITRE ATT&CK techniques and linked evidence.

---

# Purpose

The Attack Genome serves as:

* Behavioral fingerprint of an incident
* Historical memory artifact
* Similarity search input
* Investigation replay source
* Training and knowledge preservation asset

---

# Design Goals

## Human Readable

An analyst should immediately understand the genome.

Example:

```text
T1566 → T1059 → T1003 → T1021
```

---

## Machine Comparable

Genomes must support:

* Similarity scoring
* Clustering
* Ranking
* Historical retrieval

---

## Versioned

A genome evolves during investigation.

New evidence may extend or refine the genome.

---

## Evidence Linked

Every technique in a genome must reference supporting evidence.

---

## ATT&CK Aligned

All behavioral stages must use MITRE ATT&CK identifiers.

---

# Definition

An Attack Genome consists of:

```text
Genome
├── Metadata
├── Technique Sequence
├── Entity Set
├── Evidence References
├── Version History
└── Investigation Context
```

---

# Genome Structure

## Canonical Schema

```json
{
  "genome_id": "gen-001",
  "incident_id": "inc-001",
  "version": 1,
  "created_at": "2026-06-16T10:00:00Z",
  "sequence": [],
  "entities": [],
  "evidence": [],
  "metadata": {}
}
```

---

# Genome Components

## 1. Metadata

Descriptive information.

### Schema

```json
{
  "title": "Credential Theft Investigation",
  "analyst": "analyst01",
  "severity": "high",
  "status": "active"
}
```

### Fields

| Field    | Type   | Required |
| -------- | ------ | -------- |
| title    | string | Yes      |
| analyst  | string | No       |
| severity | string | No       |
| status   | string | Yes      |

---

# 2. Technique Sequence

The ordered behavioral sequence.

This is the primary genome representation.

---

## Example

```text
T1566
↓
T1059
↓
T1003
↓
T1021
```

---

## JSON Representation

```json
{
  "sequence": [
    "T1566",
    "T1059",
    "T1003",
    "T1021"
  ]
}
```

---

## Rules

### Rule 1

Order matters.

Valid:

```text
T1566 → T1059 → T1003
```

Not equivalent to:

```text
T1003 → T1566 → T1059
```

---

### Rule 2

Duplicates allowed.

Example:

```text
T1059 → T1059 → T1059
```

Repeated execution may be meaningful.

---

### Rule 3

Only valid ATT&CK IDs permitted.

Example:

```text
T1059
T1566
T1003
```

Invalid:

```text
PowerShell
Credential Dumping
```

Store ATT&CK IDs, not free text.

---

# 3. Technique Node

Each technique contains additional information.

## Schema

```json
{
  "technique_id": "T1059",
  "name": "Command and Scripting Interpreter",
  "timestamp": "2026-06-16T10:05:00Z",
  "confidence": 0.92
}
```

---

## Fields

| Field        | Type     |
| ------------ | -------- |
| technique_id | string   |
| name         | string   |
| timestamp    | datetime |
| confidence   | float    |

---

# 4. Entities

Entities represent artifacts observed during the incident.

---

## Supported Entity Types

### Process

```json
{
  "type": "process",
  "value": "powershell.exe"
}
```

---

### User

```json
{
  "type": "user",
  "value": "administrator"
}
```

---

### File

```json
{
  "type": "file",
  "value": "mimikatz.exe"
}
```

---

### Hash

```json
{
  "type": "hash",
  "value": "sha256-value"
}
```

---

### IP Address

```json
{
  "type": "ip",
  "value": "10.0.0.5"
}
```

---

### Domain

```json
{
  "type": "domain",
  "value": "evil-domain.com"
}
```

---

# Entity Schema

```json
{
  "entity_id": "ent-001",
  "type": "process",
  "value": "powershell.exe",
  "first_seen": "2026-06-16T10:01:00Z"
}
```

---

# 5. Evidence References

Every genome must be traceable to evidence.

---

## Evidence Schema

```json
{
  "evidence_id": "evt-001",
  "source": "sysmon",
  "event_id": "sysmon-123"
}
```

---

## Supported Sources

* Sysmon
* Wazuh
* Suricata
* Zeek
* Auditd
* Manual Upload

---

# 6. Technique Evidence Mapping

Each technique must reference supporting evidence.

---

## Example

```json
{
  "technique": "T1059",
  "evidence": [
    "evt-001",
    "evt-002"
  ]
}
```

---

# 7. Genome Versioning

Investigations evolve.

The genome must support versions.

---

## Example

### Version 1

```text
T1566 → T1059
```

---

### Version 2

```text
T1566 → T1059 → T1003
```

---

### Version 3

```text
T1566 → T1059 → T1003 → T1021
```

---

## Version Schema

```json
{
  "version": 3,
  "previous_version": 2,
  "created_at": "2026-06-16T11:00:00Z"
}
```

---

# Genome Confidence

Each genome receives an overall confidence score.

---

## Formula

```text
Mapped Techniques
-------------------------
Expected Techniques
```

Example:

```text
0.87
```

---

## Range

```text
0.0 - 1.0
```

---

# Similarity Representation

The genome serves as the primary similarity object.

---

## Input

```text
[T1566,T1059,T1003,T1021]
```

---

## Output

```json
{
  "incident_id": "inc-012",
  "score": 0.87
}
```

---

# Genome Serialization

## Storage Format

JSONB

PostgreSQL

---

## Example

```json
{
  "genome_id": "gen-001",
  "incident_id": "inc-001",
  "version": 1,
  "sequence": [
    "T1566",
    "T1059",
    "T1003",
    "T1021"
  ],
  "entities": [
    {
      "type": "process",
      "value": "powershell.exe"
    }
  ]
}
```

---

# Replay Requirements

A genome must support replay.

---

## Minimum Replay Data

* Technique sequence
* Timestamps
* Entities
* Evidence references

---

## Replay Output

```text
09:01  T1566  Phishing
09:05  T1059  PowerShell
09:08  T1003  Credential Dumping
09:10  T1021  Remote Services
```

---

# Validation Rules

## Rule 1

Genome must contain at least one technique.

---

## Rule 2

All techniques must be valid ATT&CK IDs.

---

## Rule 3

Version number must be positive.

---

## Rule 4

Every technique must have at least one evidence reference.

---

## Rule 5

Evidence references must exist.

---

# Example Genome

```json
{
  "genome_id": "gen-001",
  "incident_id": "inc-001",
  "version": 3,
  "created_at": "2026-06-16T10:00:00Z",
  "sequence": [
    "T1566",
    "T1059",
    "T1003",
    "T1021"
  ],
  "entities": [
    {
      "type": "process",
      "value": "powershell.exe"
    },
    {
      "type": "process",
      "value": "lsass.exe"
    },
    {
      "type": "ip",
      "value": "10.0.0.5"
    }
  ],
  "confidence": 0.91
}
```

---

# ChronicleX Genome Thesis

Traditional platforms store:

```text
Logs
Alerts
Reports
```

ChronicleX stores:

```text
Behavior
```

The Attack Genome is the canonical behavioral representation of a cyber incident and serves as the foundation for comparison, replay, institutional memory, and future analysis. 
