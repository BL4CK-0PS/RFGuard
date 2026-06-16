## ChronicleX Architecture

The architecture should reflect the thesis:

> **Telemetry → Evidence → Behavior → Memory**

Not:

> Telemetry → Dashboard → Another Dashboard → AI Dashboard.

The entire system exists to transform raw security events into a reusable attack genome.

---

# High-Level Architecture

```text
                    ┌────────────────────┐
                    │ Attack Simulation  │
                    │  (Juice Shop Lab)  │
                    └──────────┬─────────┘
                               │
                               ▼
                    ┌────────────────────┐
                    │ Telemetry Sources  │
                    └──────────┬─────────┘
                               │
        ┌──────────────────────┼──────────────────────┐
        │                      │                      │
        ▼                      ▼                      ▼
 ┌─────────────┐       ┌─────────────┐       ┌─────────────┐
 │   Sysmon    │       │   Suricata  │       │   Wazuh     │
 │ Host Events │       │ Net Events  │       │ Correlation │
 └──────┬──────┘       └──────┬──────┘       └──────┬──────┘
        │                     │                     │
        └─────────────────────┼─────────────────────┘
                              │
                              ▼
                 ┌────────────────────────┐
                 │ Event Normalization    │
                 └────────────┬───────────┘
                              │
                              ▼
                 ┌────────────────────────┐
                 │ Evidence Store         │
                 │ PostgreSQL             │
                 └────────────┬───────────┘
                              │
                              ▼
                 ┌────────────────────────┐
                 │ ATT&CK Mapper          │
                 └────────────┬───────────┘
                              │
                              ▼
                 ┌────────────────────────┐
                 │ Genome Builder         │
                 └────────────┬───────────┘
                              │
                ┌─────────────┼─────────────┐
                │             │             │
                ▼             ▼             ▼
      ┌─────────────┐ ┌─────────────┐ ┌─────────────┐
      │ Case Store  │ │ Graph Store │ │ Similarity  │
      │ PostgreSQL  │ │ NetworkX    │ │ Engine      │
      └──────┬──────┘ └──────┬──────┘ └──────┬──────┘
             │               │              │
             └───────────────┼──────────────┘
                             │
                             ▼
                ┌────────────────────────┐
                │ Investigation API      │
                │ FastAPI                │
                └────────────┬───────────┘
                             │
                             ▼
                ┌────────────────────────┐
                │ React Frontend         │
                └────────────────────────┘
```

---

# Layer 1: Telemetry Collection

## Purpose

Capture evidence.

Not alerts.

Evidence.

---

## Windows

### Sysmon

Collect:

```json
{
  "process_creation": true,
  "network_connection": true,
  "file_creation": true,
  "registry_modification": true
}
```

Example:

```text
powershell.exe
cmd.exe
rundll32.exe
lsass.exe
```

---

## Network

### Suricata

Collect:

```text
DNS
HTTP
TLS
IDS Alerts
```

Example:

```text
host1 → evil-domain.com
host1 → 185.x.x.x
```

---

## Correlation

### Wazuh

Responsibilities:

```text
Collect Logs
Parse Logs
Tag Events
Attach ATT&CK IDs
```

Wazuh gives you:

```text
Event
Severity
Rule
Technique
Timestamp
```

---

# Layer 2: Event Normalization

Raw logs are garbage for comparison.

Normalize everything.

## Input

Sysmon:

```json
{
  "Image": "powershell.exe",
  "CommandLine": "...",
  "EventID": 1
}
```

Suricata:

```json
{
  "src_ip": "...",
  "dest_ip": "...",
  "alert": "..."
}
```

---

## Output

Unified Event

```json
{
  "timestamp": "...",
  "host": "...",
  "event_type": "process_creation",
  "entity": "powershell.exe",
  "source": "sysmon"
}
```

This becomes the common language.

---

# Layer 3: Evidence Store

## PostgreSQL

Tables:

```text
incidents
events
entities
genomes
similarity_scores
reports
```

---

## Incident Table

```sql
incident_id
title
created_at
status
```

---

## Event Table

```sql
event_id
incident_id
timestamp
source
event_type
raw_data
```

---

## Genome Table

```sql
genome_id
incident_id
sequence
version
```

Example:

```json
[
  "T1566",
  "T1059",
  "T1003",
  "T1021"
]
```

---

# Layer 4: ATT&CK Mapper

## Purpose

Convert evidence into behaviors.

Example:

```text
powershell.exe
```

maps to:

```text
T1059
Command and Scripting Interpreter
```

---

### Mapping Rule

```python
if process == "powershell.exe":
    technique = "T1059"
```

---

### Output

```json
{
  "event_id": 142,
  "technique": "T1059"
}
```

---

# Layer 5: Genome Builder

This is the heart of ChronicleX.

---

Input:

```text
T1566
T1059
T1003
T1021
```

Output:

```json
{
  "incident": "Case-17",
  "genome": [
    "T1566",
    "T1059",
    "T1003",
    "T1021"
  ]
}
```

---

## Genome Object

```python
class AttackGenome:
    techniques: List[str]
    entities: List[str]
    timestamps: List[str]
```

---

# Layer 6: Evidence Graph

Purpose:

Represent relationships.

---

Node Types

```text
Process
User
File
Host
IP
Domain
Hash
Technique
```

---

Edges

```text
spawned_by
accessed
connected_to
executed
observed_at
```

---

Example

```text
User
 │
 ▼
powershell.exe
 │
 ▼
lsass.exe
 │
 ▼
Credential Dump
```

Store in:

```python
NetworkX
```

For MVP.

No Neo4j.

---

# Layer 7: Similarity Engine

The second core component.

---

## Genome Similarity

Compare:

```text
Case A:
[T1566,T1059,T1003,T1021]

Case B:
[T1566,T1059,T1003,T1041]
```

Algorithms:

```text
Levenshtein
LCS
SequenceMatcher
```

---

## Entity Similarity

Compare:

```text
IPs
Hashes
Domains
Users
Processes
```

Algorithm:

```text
Jaccard Similarity
```

---

## Final Score

```python
score =
0.7 * genome_similarity +
0.3 * entity_similarity
```

Output:

```json
{
  "case_id": 12,
  "score": 0.87
}
```

---

# Layer 8: Investigation API

## FastAPI

Endpoints:

### Create Incident

```http
POST /incidents
```

---

### Upload Telemetry

```http
POST /telemetry
```

---

### Generate Genome

```http
POST /genome/generate
```

---

### Similar Cases

```http
GET /cases/{id}/similar
```

---

### Evidence Graph

```http
GET /cases/{id}/graph
```

---

### Generate Report

```http
POST /report
```

---

# Layer 9: Investigation Workspace

This is what judges see.

---

## Left Panel

Timeline

```text
09:01 Phishing
09:05 PowerShell
09:08 Credential Dump
09:10 Lateral Movement
```

---

## Center Panel

Genome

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

## Right Panel

Similar Cases

```text
Case-12
87%

Case-03
82%

Case-19
76%
```

---

## Graph Explorer

```text
Host
 ↓
PowerShell
 ↓
LSASS
 ↓
Credential Access
```

---

# Layer 10: Reporting Engine

Generate:

```text
Incident Summary
Timeline
ATT&CK Matrix
Genome
Evidence
Similar Cases
Recommendations
```

Export:

```text
PDF
```

---

# Deployment Architecture

```text
Docker Compose

frontend
backend
postgres
wazuh
suricata
```

```yaml
services:
  frontend:
  backend:
  postgres:
  wazuh:
  suricata:
```

One command:

```bash
docker compose up
```

---

# Ownership Mapping

### Member 1

**Platform & Workspace**

Owns:

```text
React
FastAPI
Reports
Timeline
Case Views
```

---

### Member 2

**Genome & Similarity**

Owns:

```text
ATT&CK Mapping
Genome Builder
Similarity Engine
Historical Cases
```

---

### Member 3

**Telemetry & Infrastructure**

Owns:

```text
Sysmon
Wazuh
Suricata
Docker
Normalization Pipeline
```

---

# The Single Most Important Data Flow

If everything else breaks, this must work:

```text
Attack
   ↓
Telemetry
   ↓
ATT&CK Mapping
   ↓
Genome
   ↓
Similarity Search
   ↓
Historical Match
```

If a judge can watch an attack produce:

```text
[T1566 → T1059 → T1003 → T1021]

87% Similar to Case-12
```

and then inspect the evidence behind that result, you've proven the entire ChronicleX thesis. Everything else is supporting infrastructure wrapped around that one moment. 
