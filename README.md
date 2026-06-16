# Team Structure & Responsibility Matrix

## Project

ChronicleX: Cyber Incident Genome Platform

---

# Team Philosophy

Each member owns one critical layer of the platform.

Every layer must be independently deliverable and demonstrable.

Ownership means:

* Design
* Implementation
* Testing
* Documentation

for that component.

---

# Team Overview

| Member   | Role                            | Primary Domain          |
| -------- | ------------------------------- | ----------------------- |
| IR0k | Investigation Platform Lead     | Analyst Experience      |
| Shreyanth | Attack Genome Lead              | Behavioral Intelligence |
| 0R30 | Telemetry & Infrastructure Lead | Evidence Collection     |

---

# IR0k

## Investigation Platform Lead

### Mission

Build everything the analyst interacts with.

Responsible for turning ChronicleX into a usable product.

---

# Owns

## Frontend

### Incident Dashboard

Displays:

```text
Incident Overview
Statistics
Recent Investigations
```

---

### Timeline Panel

Displays:

```text
Events
Timestamps
ATT&CK Techniques
```

---

### Genome Viewer

Displays:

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

### Similar Incident Viewer

Displays:

```text
INC-012
87%
```

---

### Evidence Graph UI

Displays:

```text
Processes
Users
IPs
Relationships
```

---

### Incident Comparison UI

Displays:

```text
Current Genome
Historical Genome
```

---

## Reporting UI

Responsible for:

```text
Generate Report
Download Report
View Report
```

---

# Deliverables

```text
React Application

Timeline View

Genome View

Graph View

Comparison View

Report View
```

---

# Shreyanth

## Attack Genome & Intelligence Lead

### Mission

Build the ChronicleX core innovation.

Responsible for transforming telemetry into reusable attack genomes.

---

# Owns

## ATT&CK Mapping Engine

Responsibilities:

```text
Event Mapping
Technique Validation
Confidence Scoring
```

---

## Genome Engine

Responsibilities:

```text
Genome Creation
Genome Versioning
Genome Validation
```

---

## Similarity Engine

Responsibilities:

```text
Behavior Similarity

Entity Similarity

Similarity Ranking
```

---

## Historical Case Engine

Responsibilities:

```text
Case Retrieval
Comparison Logic
```

---

## Genome Research

Responsibilities:

```text
Genome Specification
Similarity Design
```

---

# Deliverables

```text
ATT&CK Mapper

Genome Generator

Genome Versioning

Similarity Engine

Historical Matching
```

---

# 0R30

## Telemetry & Infrastructure Lead

### Mission

Build the evidence collection and deployment pipeline.

Responsible for transforming telemetry into normalized events.

---

# Owns

## Sysmon Integration

Responsibilities:

```text
Collection
Parsing
Validation
```

---

## Suricata Integration

Responsibilities:

```text
Alert Collection
Network Evidence
```

---

## Event Normalization

Responsibilities:

```text
Raw Events
↓
Normalized Events
```

---

## PostgreSQL

Responsibilities:

```text
Schema
Migrations
Data Storage
```

---

## Docker Infrastructure

Responsibilities:

```text
Containers
Compose
Deployment
```

---

## Demo Environment

Responsibilities:

```text
Sample Incidents
Attack Lab
Historical Cases
```

---

# Deliverables

```text
Telemetry Pipeline

Database

Docker Environment

Sample Dataset

Attack Simulation
```

---

# Shared Ownership

The following tasks require all members.

---

# Architecture

Owners:

```text
IR0k
Shreyanth
0R30
```

---

# Documentation

Owners:

```text
All
```

---

# Final Integration

Owners:

```text
All
```

---

# Demo Preparation

Owners:

```text
All
```

---

# Presentation

Owners:

```text
All
```

---

# Development Timeline

## Phase 1

Foundation

---

### IR0k

```text
React Setup

Layout Skeleton

Routing
```

---

### Shreyanth

```text
Genome Schema

Technique Mapping Rules

Similarity Design
```

---

### 0R30

```text
Docker Setup

PostgreSQL

Sysmon Collection
```

---

# Phase 2

Core Features

---

### IR0k

```text
Timeline

Genome Viewer

Graph Viewer
```

---

### Shreyanth

```text
ATT&CK Mapper

Genome Generator

Similarity Engine
```

---

### 0R30

```text
Normalizer

Storage Layer

Telemetry Pipeline
```

---

# Phase 3

Integration

---

### IR0k

```text
API Integration

Workspace Polish
```

---

### Shreyanth

```text
Historical Cases

Similarity Ranking
```

---

### 0R30

```text
Data Flow

Demo Dataset
```

---

# Phase 4

Demo

---

### IR0k

```text
Presentation UI
```

---

### Shreyanth

```text
Similarity Demonstration
```

---

### 0R30

```text
Attack Simulation
```

---

# Equal Workload Validation

## IR0k

Primary Systems:

```text
Frontend
Workspace
Visualization
Reports
```

Estimated Contribution:

```text
33%
```

---

## Shreyanth

Primary Systems:

```text
Genome
ATT&CK
Similarity
Historical Matching
```

Estimated Contribution:

```text
33%
```

---

## 0R30

Primary Systems:

```text
Telemetry
Database
Infrastructure
Deployment
```

Estimated Contribution:

```text
33%
```

---

# Accountability Matrix

| System              | Owner    |
| ------------------- | -------- |
| Frontend            | IR0k |
| Timeline            | IR0k |
| Genome Viewer       | IR0k |
| Report UI           | IR0k |
| ATT&CK Mapper       | Shreyanth |
| Genome Engine       | Shreyanth |
| Similarity Engine   | Shreyanth |
| Historical Matching | Shreyanth |
| Sysmon Integration  | 0R30 |
| Event Normalization | 0R30 |
| Database            | 0R30 |
| Docker              | 0R30 |
| Demo Environment    | 0R30 |

---

# Team Success Definition

The project is considered complete when:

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
Workspace
↓
Report
```

works end-to-end.

Each team member owns one major section of that pipeline and is responsible for ensuring their section is production-ready for the final demonstration. 
