# Product Roadmap

## ChronicleX

Cyber Incident Genome Platform

---

# Vision

ChronicleX transforms cyber incidents into reusable attack genomes that preserve institutional memory and enable analysts to investigate new incidents using historical knowledge.

The long-term vision is to become the system of record for cyber investigations, where incidents are stored as structured behavioral genomes rather than disconnected events and reports.

---

# Guiding Principle

Every roadmap item must strengthen one of the following:

```text
Evidence
Behavior
Memory
```

Features that do not improve those pillars should not be prioritized.

---

# Product Evolution

## Stage 0

Traditional Security Workflow

```text
Logs
↓
Alerts
↓
Investigation
↓
PDF Report
↓
Knowledge Lost
```

---

## Stage 1

ChronicleX MVP

```text
Logs
↓
ATT&CK Mapping
↓
Genome
↓
Similarity Search
↓
Historical Reuse
```

---

## Stage 2

Investigation Intelligence

```text
Incidents
↓
Genomes
↓
Pattern Discovery
↓
Knowledge Base
```

---

## Stage 3

Cyber Incident Memory Platform

```text
Organization
↓
Incident Memory
↓
Behavioral Intelligence
↓
Continuous Learning
```

---

# V1.0 MVP

## Objective

Prove the Attack Genome concept.

---

## Features

### Telemetry Ingestion

Sources:

* Sysmon
* Suricata
* Wazuh

Status:

```text
Required
```

---

### ATT&CK Mapping

Convert evidence into ATT&CK techniques.

Status:

```text
Required
```

---

### Genome Generation

Generate ordered ATT&CK sequences.

Status:

```text
Required
```

---

### Similarity Engine

Compare incidents.

Status:

```text
Required
```

---

### Investigation Workspace

Provide analyst interface.

Status:

```text
Required
```

---

### PDF Reporting

Generate investigation reports.

Status:

```text
Required
```

---

# V1.1

## Objective

Improve investigation quality.

---

### Genome Version History

Track investigation evolution.

Example:

```text
Version 1
↓
Version 2
↓
Version 3
```

---

### Analyst Notes

Attach findings to incidents.

---

### ATT&CK Matrix View

Visualize observed tactics and techniques.

---

### Incident Comparison View

Side-by-side genome comparison.

---

### Evidence Filtering

Filter by:

* Technique
* Host
* User
* Source

---

# V1.2

## Objective

Improve knowledge reuse.

---

### Similarity Explanations

Display:

```text
Shared Techniques
Shared Entities
Unique Behaviors
```

---

### Outcome Tracking

Store investigation outcomes.

Examples:

```text
Credential Theft
Ransomware
Data Exfiltration
Domain Compromise
```

---

### Historical Recommendations

Example:

```text
Past incidents with this genome
often progressed to:

T1078
Valid Accounts
```

---

### Saved Investigation Playbooks

Store analyst workflows.

---

# V2.0

## Objective

Scale institutional memory.

---

### Multi-User Support

Capabilities:

* Multiple analysts
* Shared investigations
* Collaboration

---

### Role-Based Access Control

Roles:

```text
Administrator
Analyst
Viewer
```

---

### Team Knowledge Repository

Search across:

* Incidents
* Genomes
* Reports

---

### Incident Tagging

Examples:

```text
Ransomware
APT
Credential Access
Lateral Movement
```

---

### Advanced Search

Search by:

* ATT&CK Techniques
* Entities
* Outcomes

---

# V2.1

## Objective

Improve behavioral analysis.

---

### Genome Clustering

Group similar incidents.

Example:

```text
Cluster A
Credential Theft

Cluster B
Data Exfiltration
```

---

### Campaign Discovery

Identify related incidents.

---

### Technique Frequency Analysis

Determine:

```text
Most Common Techniques
```

---

### Trend Analysis

Determine:

```text
Most Common Behaviors
Over Time
```

---

# V3.0

## Objective

Behavioral Intelligence Platform

---

### Organization-Wide Genome Library

Store all historical attack genomes.

---

### Cross-Incident Analytics

Analyze:

```text
Techniques
Outcomes
Patterns
```

---

### Threat Hunting Support

Query Examples:

```text
Show all incidents containing T1003

Show all incidents similar to INC-012

Show all incidents involving PowerShell
```

---

### Interactive Investigation Replay

Replay attacker activity.

---

# Research Track

The following features are intentionally excluded from the MVP.

---

## Genome Embeddings

Represent attack genomes as vectors.

Potential Benefits:

```text
Improved Similarity
Clustering
Pattern Discovery
```

---

## Graph-Based Similarity

Compare evidence graphs directly.

Potential Benefits:

```text
Richer Structural Analysis
```

---

## Campaign Modeling

Detect long-running attacker campaigns.

---

## Behavioral Forecasting

Estimate likely next techniques.

Example:

```text
Observed:

T1566
T1059
T1003

Historically Followed By:

T1021
```

---

## ATT&CK Path Analysis

Study common attacker progression patterns.

---

# Explicit Non-Goals

The following are not roadmap priorities.

---

## Security Copilot

Not a goal.

---

## Chat Interface

Not a goal.

---

## LLM Agent

Not a goal.

---

## Autonomous Investigation

Not a goal.

---

## AI SOC Assistant

Not a goal.

---

## Generic SIEM

Not a goal.

---

## Generic Dashboard

Not a goal.

---

# Commercialization Roadmap

## Phase 1

Student Project

Goal:

Validate concept.

---

## Phase 2

Research Platform

Goal:

Demonstrate Attack Genome methodology.

---

## Phase 3

Internal Security Teams

Goal:

Institutional memory preservation.

---

## Phase 4

Enterprise Deployment

Goal:

Organization-wide incident knowledge platform.

---

# Success Metrics

## V1

Measure:

```text
Genome Generation Time
Similarity Accuracy
Report Generation Time
```

---

## V2

Measure:

```text
Historical Case Usage
Investigation Time Reduction
```

---

## V3

Measure:

```text
Knowledge Retention
Cross-Team Reuse
Behavioral Discovery
```

---

# Roadmap Summary

## MVP

```text
Telemetry
↓
ATT&CK
↓
Genome
↓
Similarity
↓
Report
```

---

## V2

```text
Incidents
↓
Knowledge Repository
↓
Team Collaboration
```

---

## V3

```text
Incident Memory Platform
↓
Behavioral Intelligence
```

---

# ChronicleX Long-Term Thesis

Security platforms have spent decades optimizing event storage.

ChronicleX focuses on incident memory.

The roadmap is centered on one idea:

```text
Every investigated incident should become reusable organizational knowledge.
```

Attack genomes are the mechanism that makes that possible. 
