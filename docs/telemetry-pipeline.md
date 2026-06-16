# Telemetry Pipeline

## Version

1.0

---

# Overview

The Telemetry Pipeline is responsible for collecting, normalizing, and preparing security evidence for behavioral analysis.

ChronicleX does not directly analyze raw logs.

Instead, telemetry is transformed into normalized events that can be mapped to MITRE ATT&CK techniques and used to generate attack genomes.

---

# Pipeline Goal

Convert:

```text
Raw Telemetry
```

into:

```text
Normalized Events
↓
ATT&CK Techniques
↓
Attack Genome
```

---

# Design Principles

## Evidence First

Raw evidence must be preserved.

---

## Vendor Agnostic

ChronicleX should support multiple telemetry sources.

---

## Deterministic

Identical telemetry should always produce identical normalized events.

---

## ATT&CK-Oriented

Collected telemetry must support ATT&CK mapping.

---

# Pipeline Architecture

```text
Telemetry Sources
        │
        ▼

Collection Layer
        │
        ▼

Normalization Layer
        │
        ▼

Event Store
        │
        ▼

ATT&CK Mapping Engine
        │
        ▼

Genome Generation
```

---

# Data Flow

```text
Sysmon
Suricata
Wazuh
        │
        ▼

Raw Events
        │
        ▼

Normalizer
        │
        ▼

ChronicleX Event Schema
        │
        ▼

ATT&CK Mapping
        │
        ▼

Genome
```

---

# Supported Telemetry Sources

## Sysmon

### Purpose

Host-based telemetry.

---

### Platform

```text
Windows
```

---

### Collected Events

```text
Process Creation
Process Access
Network Connections
File Creation
Registry Changes
Driver Loads
Image Loads
```

---

### Relevant Event IDs

| Event ID | Description           |
| -------- | --------------------- |
| 1        | Process Creation      |
| 3        | Network Connection    |
| 7        | Image Loaded          |
| 10       | Process Access        |
| 11       | File Create           |
| 13       | Registry Modification |

---

### Example

```json
{
  "EventID": 1,
  "Image": "powershell.exe",
  "CommandLine": "powershell -enc ..."
}
```

---

# Suricata

## Purpose

Network telemetry.

---

## Collected Events

```text
DNS
HTTP
TLS
Alerts
Flows
```

---

## Example

```json
{
  "src_ip": "10.0.0.5",
  "dest_ip": "8.8.8.8",
  "alert": {
    "signature": "Suspicious DNS Query"
  }
}
```

---

# Wazuh

## Purpose

Security event aggregation and enrichment.

---

## Collected Data

```text
Alerts
Rule Matches
ATT&CK Tags
Agent Events
```

---

## Example

```json
{
  "rule": {
    "id": 100001
  },
  "mitre": {
    "id": [
      "T1059"
    ]
  }
}
```

---

# Future Sources

## Auditd

Linux telemetry.

---

## Zeek

Network monitoring.

---

## OSQuery

Endpoint visibility.

---

# Collection Layer

## Purpose

Receive telemetry from supported sources.

---

## Responsibilities

```text
Ingestion
Validation
Raw Storage
Forwarding
```

---

## Inputs

```text
JSON
NDJSON
Log Files
API Payloads
```

---

## Outputs

```text
Raw Event Records
```

---

# Raw Event Storage

## Purpose

Preserve original evidence.

---

## Requirements

Raw events must never be modified.

---

## Storage Example

```json
{
  "source": "sysmon",
  "raw_data": {
    "EventID": 1,
    "Image": "powershell.exe"
  }
}
```

---

# Normalization Layer

## Purpose

Convert source-specific telemetry into a common schema.

---

# ChronicleX Event Schema

Every telemetry source must map into this format.

```json
{
  "event_id": "evt-001",
  "timestamp": "2026-06-16T10:00:00Z",
  "source": "sysmon",
  "host": "workstation-01",
  "event_type": "process_creation",
  "entity_type": "process",
  "entity_value": "powershell.exe",
  "raw_reference": "raw-001"
}
```

---

# Normalized Fields

| Field         | Description               |
| ------------- | ------------------------- |
| event_id      | Internal identifier       |
| timestamp     | UTC timestamp             |
| source        | Telemetry source          |
| host          | Hostname                  |
| event_type    | Event category            |
| entity_type   | Entity type               |
| entity_value  | Entity value              |
| raw_reference | Link to original evidence |

---

# Event Types

## Process Events

Examples:

```text
process_creation
process_access
process_termination
```

---

## Network Events

Examples:

```text
network_connection
dns_request
http_request
```

---

## File Events

Examples:

```text
file_create
file_delete
file_modify
```

---

## Registry Events

Examples:

```text
registry_modify
registry_create
```

---

# Entity Types

Supported values:

```text
process
user
file
ip
domain
hash
host
registry
```

---

# Normalization Examples

## Sysmon Process Creation

Input:

```json
{
  "EventID": 1,
  "Image": "powershell.exe"
}
```

Output:

```json
{
  "event_type": "process_creation",
  "entity_type": "process",
  "entity_value": "powershell.exe"
}
```

---

## Suricata DNS Event

Input:

```json
{
  "dns": {
    "query": "evil-domain.com"
  }
}
```

Output:

```json
{
  "event_type": "dns_request",
  "entity_type": "domain",
  "entity_value": "evil-domain.com"
}
```

---

# Event Validation

## Required Fields

```text
timestamp
source
event_type
entity_type
entity_value
```

---

## Invalid Events

Events missing required fields are marked:

```text
INVALID
```

and stored separately.

---

# Event Enrichment

## Purpose

Add contextual information.

---

## Examples

```text
Hostname
Username
ATT&CK Tags
```

---

## Example

Before:

```json
{
  "entity_value": "powershell.exe"
}
```

After:

```json
{
  "entity_value": "powershell.exe",
  "username": "administrator"
}
```

---

# Event Storage

## Database Table

```text
events
```

---

## Storage Flow

```text
Raw Event
↓
Normalized Event
↓
Database
```

---

# ATT&CK Mapping Input

Normalized events are passed to the ATT&CK Mapping Engine.

Example:

```json
{
  "event_type": "process_creation",
  "entity_value": "powershell.exe"
}
```

---

# ATT&CK Mapping Output

```json
{
  "technique_id": "T1059",
  "confidence": 0.95
}
```

---

# Error Handling

## Collection Failure

Action:

```text
Retry
Log Error
```

---

## Normalization Failure

Action:

```text
Store Raw Event
Mark Invalid
```

---

## Mapping Failure

Action:

```text
Store Event
Mark Unmapped
```

---

# Performance Targets

## MVP

Expected Dataset:

```text
100 - 10,000 Events
```

---

## Processing Time

Target:

```text
< 1 Second
```

per ingestion batch.

---

# Demo Dataset

## Recommended Attack

```text
Phishing
↓
PowerShell
↓
Credential Dumping
↓
Lateral Movement
```

---

## Generated Techniques

```text
T1566
T1059
T1003
T1021
```

---

# Telemetry Ownership

## Team Member 3

Primary Responsibilities:

```text
Sysmon Setup
Suricata Setup
Wazuh Integration
Docker Services
Normalization Pipeline
```

---

# MVP Requirements

Required:

```text
Sysmon
Normalization
Event Storage
ATT&CK Mapping Input
```

---

Optional:

```text
Wazuh
Suricata
Zeek
Auditd
```

---

# Future Enhancements

## Additional Sources

```text
OSQuery
Auditd
Zeek
Elastic
CrowdStrike
```

---

## Real-Time Streaming

```text
Kafka
Redis Streams
```

Not required for MVP.

---

## Cloud Connectors

```text
AWS
Azure
GCP
```

Not required for MVP.

---

# Telemetry Pipeline Success Criteria

A telemetry source is considered successfully integrated when:

```text
Raw Event
↓
Normalized Event
↓
ATT&CK Technique
↓
Genome Node
```

can be produced automatically.

---

# ChronicleX Telemetry Thesis

Telemetry is not the product.

Events are not the product.

The purpose of the telemetry pipeline is to transform evidence into behavior.

ChronicleX uses telemetry as the foundation for constructing attack genomes, enabling incidents to be stored, compared, and reused as organizational memory. 
