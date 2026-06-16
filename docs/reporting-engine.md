# Reporting Engine

## Version

1.0

---

# Overview

The Reporting Engine generates investigation reports from ChronicleX incidents.

Reports summarize:

* Incident details
* Timeline reconstruction
* ATT&CK techniques
* Attack genome
* Evidence summary
* Similar incidents
* Analyst findings

The purpose is to provide a portable investigation artifact that preserves institutional knowledge.

---

# Objectives

The Reporting Engine must:

1. Summarize an incident.
2. Preserve attack behavior.
3. Provide evidence traceability.
4. Highlight historical similarities.
5. Support knowledge transfer.

---

# Design Principles

## Behavior First

Reports focus on attacker behavior rather than raw telemetry.

---

## Explainable

Every conclusion must reference supporting evidence.

---

## Portable

Reports must be viewable outside ChronicleX.

---

## Reproducible

Generated reports should be deterministic.

The same incident should produce the same report.

---

# Report Generation Flow

```text
Incident
      ↓
Timeline
      ↓
Genome
      ↓
Similarity Analysis
      ↓
Evidence Summary
      ↓
PDF Generation
```

---

# Report Types

## Investigation Report

Primary report type.

Purpose:

Complete incident summary.

---

## Executive Report

Future version.

Purpose:

Management-focused summary.

---

## Comparison Report

Future version.

Purpose:

Compare multiple incidents.

---

# Report Format

## MVP

```text
PDF
```

---

## Future

```text
HTML
JSON
DOCX
```

---

# Report Structure

## Section 1

Executive Summary

---

## Section 2

Incident Overview

---

## Section 3

Timeline Reconstruction

---

## Section 4

ATT&CK Analysis

---

## Section 5

Attack Genome

---

## Section 6

Evidence Summary

---

## Section 7

Similar Incidents

---

## Section 8

Analyst Notes

---

## Section 9

Appendix

---

# Section 1: Executive Summary

## Purpose

Provide quick understanding of the incident.

---

## Contents

```text
Incident Name
Severity
Status
Observed Techniques
Investigation Outcome
```

---

## Example

```text
Incident:
Credential Theft Investigation

Severity:
High

Status:
Resolved

Observed Techniques:
4

Most Similar Historical Case:
INC-012 (87%)
```

---

# Section 2: Incident Overview

## Purpose

Describe the incident.

---

## Fields

```text
Incident ID
Title
Description
Created Date
Analyst
Current Genome Version
```

---

## Example

```text
Incident ID:
INC-001

Title:
Credential Theft Investigation

Genome Version:
3
```

---

# Section 3: Timeline Reconstruction

## Purpose

Display chronological attack progression.

---

## Data Source

Timeline Engine

---

## Example

```text
09:01 Email Opened

09:05 PowerShell Execution

09:08 Credential Dumping

09:10 Remote Services

09:12 Lateral Movement
```

---

## Timeline Entry Schema

```json
{
  "timestamp": "",
  "event": "",
  "technique": ""
}
```

---

# Section 4: ATT&CK Analysis

## Purpose

Summarize attacker behavior.

---

## Example

```text
Initial Access
    T1566

Execution
    T1059

Credential Access
    T1003

Lateral Movement
    T1021
```

---

## Contents

For each technique:

```text
Technique ID
Technique Name
Tactic
Confidence
```

---

# Section 5: Attack Genome

## Purpose

Present behavioral fingerprint.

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

## Genome Metadata

```text
Genome ID
Version
Confidence
```

---

## Example

```text
Genome:
GEN-001

Version:
3

Confidence:
91%
```

---

# Section 6: Evidence Summary

## Purpose

Provide supporting evidence.

---

## Categories

### Processes

```text
powershell.exe
lsass.exe
```

---

### Users

```text
administrator
```

---

### Hosts

```text
workstation-01
```

---

### Network

```text
10.0.0.5
evil-domain.com
```

---

## Evidence Table

| Type    | Value           |
| ------- | --------------- |
| Process | powershell.exe  |
| Process | lsass.exe       |
| IP      | 10.0.0.5        |
| Domain  | evil-domain.com |

---

# Section 7: Similar Incidents

## Purpose

Preserve institutional memory.

---

## Contents

```text
Top Similar Incidents
Similarity Scores
Historical Outcomes
```

---

## Example

```text
INC-012

87%

Outcome:
Domain Compromise
```

---

## Comparison Summary

### Shared Techniques

```text
T1566
T1059
T1003
T1021
```

---

### Unique Historical Techniques

```text
T1078
```

---

## Interpretation

Example:

```text
Current incident shares
87% behavioral similarity
with historical incident INC-012.

The historical incident
progressed to Domain
Compromise.
```

---

# Section 8: Analyst Notes

## Purpose

Capture investigator findings.

---

## Example

```text
Credential theft confirmed.

No evidence of exfiltration observed.

Recommend password reset and host isolation.
```

---

# Section 9: Appendix

## Purpose

Provide supporting details.

---

## Contents

```text
Entity List
Technique List
Evidence References
Report Metadata
```

---

# Report Metadata

## Schema

```json
{
  "report_id": "rep-001",
  "incident_id": "inc-001",
  "generated_at": "",
  "generated_by": "ChronicleX"
}
```

---

# Report Generation API

## Endpoint

```http
POST /incidents/{id}/report
```

---

## Request

```json
{
  "format": "pdf"
}
```

---

## Response

```json
{
  "report_id": "rep-001",
  "status": "generated"
}
```

---

# File Naming Convention

## Format

```text
INCIDENT_<ID>.pdf
```

---

## Example

```text
INCIDENT_INC-001.pdf
```

---

# Storage

## Location

```text
reports/
```

---

## Structure

```text
reports/

├── INCIDENT_INC-001.pdf
├── INCIDENT_INC-012.pdf
└── INCIDENT_INC-019.pdf
```

---

# PDF Layout

## Page 1

Executive Summary

---

## Page 2

Timeline

---

## Page 3

ATT&CK Analysis

---

## Page 4

Genome Visualization

---

## Page 5

Evidence Summary

---

## Page 6

Similar Incidents

---

## Page 7

Analyst Notes

---

# MVP Requirements

## Required

```text
Executive Summary
Timeline
Genome
Evidence Summary
Similar Incidents
PDF Export
```

---

## Optional

```text
ATT&CK Matrix Visualization
Evidence Graph Snapshot
Analyst Notes
```

---

# Failure Handling

## Missing Similarity Results

Generate report anyway.

---

## Missing Analyst Notes

Generate report anyway.

---

## Missing Evidence Graph

Generate report anyway.

---

# Success Criteria

A generated report must allow a reader to answer:

## What happened?

Timeline

---

## How did it happen?

Genome

---

## What evidence supports it?

Evidence Summary

---

## Have we seen this before?

Similar Incidents

---

## What should investigators learn from it?

Historical Outcome Analysis

---

# ChronicleX Reporting Thesis

Traditional reports preserve observations.

ChronicleX reports preserve behavior.

Instead of merely documenting an incident, the report captures the attack genome and connects it to historical investigations, allowing organizational knowledge to survive beyond individual analysts. 
