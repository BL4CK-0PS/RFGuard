# ChronicleX
## Cyber Incident Genome Platform

ChronicleX transforms cyber incidents into reusable attack genomes.

Instead of storing incidents as disconnected logs and reports, ChronicleX encodes them as ATT&CK-based behavioral genomes that can be searched, compared, replayed, and reused across investigations.

---

## Core Idea

Traditional tools store events.

ChronicleX stores incidents.

Example:

[T1566 → T1059 → T1003 → T1021]

This genome becomes:

- Searchable
- Comparable
- Replayable
- Versioned
- Reusable

---

## Team Roles

### Member 1
#### Platform & Investigation Workspace Lead

Owns:

- Frontend
- Backend APIs
- Timeline UI
- Similar Cases Panel
- Report Generation
- Demo Flow

Deliverables:

- React frontend
- FastAPI backend
- PDF export
- End-to-end user workflow

---

### Member 2
#### Attack Genome & Security Research Lead

Owns:

- ATT&CK mapping logic
- Genome schema
- Similarity engine
- Attack emulation design
- Sample incidents

Deliverables:

- Genome extractor
- Similarity scoring
- ATT&CK mappings
- Demo attack chain

---

### Member 3
#### Telemetry, Detection & Infrastructure Lead

Owns:

- Sysmon setup
- Wazuh integration
- Suricata integration
- Docker deployment
- Data ingestion pipeline

Deliverables:

- Telemetry collection
- Normalized events
- Docker environment
- Reproducible demo setup

---

# MVP Scope

## Build

- Telemetry ingestion
- ATT&CK mapping
- Evidence graph
- Genome extraction
- Similarity engine
- Investigation workspace
- PDF reporting

## Do Not Build

- LLM agents
- AI copilots
- GNNs
- Threat attribution
- Forecasting
- Kubernetes
- Custom ML pipelines

---

# Architecture

Telemetry
↓
ATT&CK Mapper
↓
Genome Generator
↓
Case Similarity Engine
↓
Investigation Workspace

---

# Milestones

## Stage 1
Repository Setup

Status:
[ ] Complete

Deliverables:

- Repository structure
- README
- Docker skeleton
- Team ownership

---

## Stage 2
Telemetry Pipeline

Status:
[ ] Complete

Deliverables:

- Sysmon logs
- Wazuh ingestion
- Suricata alerts
- Normalized event format

Owner:
Member 3

---

## Stage 3
Genome Extraction

Status:
[ ] Complete

Deliverables:

- ATT&CK mappings
- Genome schema
- Genome builder

Owner:
Member 2

---

## Stage 4
Similarity Engine

Status:
[ ] Complete

Deliverables:

- Sequence similarity
- Artifact similarity
- Ranked historical cases

Owner:
Member 2

---

## Stage 5
Workspace UI

Status:
[ ] Complete

Deliverables:

- Timeline
- Genome viewer
- Similar case explorer

Owner:
Member 1

---

## Stage 6
Reporting

Status:
[ ] Complete

Deliverables:

- PDF export
- ATT&CK summary
- Evidence summary

Owner:
Member 1

---

## Stage 7
Integration

Status:
[ ] Complete

Deliverables:

- Full pipeline
- End-to-end testing

Owners:
All

---

## Stage 8
Demo Preparation

Status:
[ ] Complete

Deliverables:

- Attack simulation
- Demo script
- Judge walkthrough

Owners:
All

---

# Demo Goal

Input:

Attack telemetry

Output:

1. Generated ATT&CK genome
2. Similar historical incident
3. Evidence comparison
4. Replayable investigation timeline
5. Auto-generated report

---

# Success Criteria

A user can:

- Load incident telemetry
- Generate an attack genome
- Retrieve similar historical incidents
- View evidence relationships
- Export a report

within 60 seconds.
