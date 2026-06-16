# Investigation Workspace

## Version

1.0

---

# Overview

The Investigation Workspace is the primary analyst interface within ChronicleX.

It provides a unified view of:

* Incident timeline
* Attack genome
* Similar incidents
* Evidence graph
* ATT&CK techniques
* Investigation reports

The workspace is designed around the ChronicleX principle:

```text
Evidence
↓
Behavior
↓
Institutional Memory
```

---

# Goals

The workspace must allow an analyst to:

1. Understand what happened.
2. Understand attacker behavior.
3. Compare against historical incidents.
4. Explore supporting evidence.
5. Generate investigation reports.

---

# Design Principles

## Incident-Centric

The workspace revolves around incidents.

Everything displayed belongs to a single incident.

---

## Evidence-Driven

Every behavioral conclusion must be traceable to evidence.

---

## Explainable

Similarity scores and ATT&CK mappings must be understandable.

---

## Minimal Cognitive Load

The analyst should not need multiple tabs to answer:

```text
What happened?
```

---

# Workspace Layout

## Main View

```text
┌─────────────────────────────────────────────────────────────┐
│                     Incident Header                         │
├─────────────────────────────────────────────────────────────┤
│ Timeline │ Attack Genome │ Similar Incidents               │
├─────────────────────────────────────────────────────────────┤
│                                                     │
│               Evidence Graph                        │
│                                                     │
├─────────────────────────────────────────────────────────────┤
│               Event & Evidence Details              │
└─────────────────────────────────────────────────────────────┘
```

---

# Layout Components

## 1. Incident Header

Displays incident metadata.

---

### Information Displayed

```text
Incident ID
Title
Status
Severity
Created Date
Current Genome Version
```

---

### Example

```text
INC-001

Credential Theft Investigation

Status: Active
Severity: High
Genome Version: 3
```

---

# 2. Timeline Panel

## Purpose

Provide chronological reconstruction.

---

## Location

Left Panel

---

## Data Source

```text
Events
ATT&CK Mappings
Timestamps
```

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

## Timeline Event Schema

```json
{
  "timestamp": "",
  "label": "",
  "technique": "",
  "event_id": ""
}
```

---

## User Actions

### Select Event

Displays evidence details.

---

### Filter

By:

* Technique
* Event Type
* Source

---

# 3. Attack Genome Panel

## Purpose

Display attacker behavior.

---

## Location

Center Panel

---

## Data Source

```text
Genome Sequence
```

---

## Example

```text
[T1566]
     ↓
[T1059]
     ↓
[T1003]
     ↓
[T1021]
```

---

## Display Requirements

Each technique must show:

```text
Technique ID
Technique Name
Timestamp
Confidence
```

---

## Example

```text
T1059

Command and Scripting Interpreter

09:05

Confidence: 0.92
```

---

## User Actions

### Expand Technique

View supporting evidence.

---

### View ATT&CK Information

Display:

* Tactic
* Technique Name
* Description

---

# 4. Similar Incidents Panel

## Purpose

Surface institutional memory.

---

## Location

Right Panel

---

## Data Source

```text
Similarity Engine
```

---

## Example

```text
Case-12
87%

Case-03
82%

Case-19
76%
```

---

## Display Requirements

Show:

```text
Incident ID
Similarity Score
Outcome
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

## User Actions

### Compare Incident

Open side-by-side comparison.

---

### View Historical Timeline

Open historical investigation.

---

### View Historical Genome

Open historical genome.

---

# 5. Evidence Graph

## Purpose

Visualize relationships.

---

## Location

Center Lower Section

---

## Data Source

```text
Entities
Relationships
Techniques
```

---

## Node Types

```text
Process
User
Host
File
IP
Domain
Hash
Technique
```

---

## Edge Types

```text
spawned_by
connected_to
accessed
downloaded
mapped_to
```

---

## Example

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
T1003
```

---

## User Actions

### Expand Node

Display related entities.

---

### Highlight Path

Display attack progression.

---

### Filter

By:

* Node Type
* Relationship Type

---

# 6. Evidence Details Panel

## Purpose

Display raw supporting evidence.

---

## Location

Bottom Panel

---

## Data Sources

```text
Events
Logs
Artifacts
Telemetry
```

---

## Example

```json
{
  "source": "sysmon",
  "event_id": "1",
  "image": "powershell.exe",
  "commandline": "powershell -enc ..."
}
```

---

## User Actions

### View Raw Event

Display original telemetry.

---

### Copy Evidence

Export selected evidence.

---

# 7. ATT&CK Matrix View

## Purpose

Display observed techniques in ATT&CK format.

---

## Access

Secondary View

---

## Example

```text
Initial Access
    ✓ T1566

Execution
    ✓ T1059

Credential Access
    ✓ T1003

Lateral Movement
    ✓ T1021
```

---

## Benefits

Provides familiar view for analysts.

---

# 8. Incident Comparison View

## Purpose

Compare current and historical incidents.

---

## Layout

```text
Current Incident
        │
        │
Historical Incident
```

---

## Example

```text
Current

T1566
T1059
T1003
T1021

Historical

T1566
T1059
T1003
T1021
T1078
```

---

## Display

### Shared Techniques

```text
T1566
T1059
T1003
T1021
```

---

### Divergent Techniques

```text
Historical:
T1078
```

---

## Similarity Breakdown

```text
Genome Similarity:
91%

Entity Similarity:
78%

Final Score:
87%
```

---

# 9. Report Generation

## Purpose

Export investigation results.

---

## User Action

Click:

```text
Generate Report
```

---

## Generated Contents

```text
Executive Summary
Timeline
ATT&CK Matrix
Genome
Evidence Graph
Similar Incidents
Analyst Notes
```

---

## Output

```text
PDF
```

---

# Navigation Flow

## Standard Workflow

```text
Open Incident
      ↓
Review Timeline
      ↓
Review Genome
      ↓
Review Similar Incidents
      ↓
Inspect Evidence
      ↓
Generate Report
```

---

# MVP Requirements

The MVP must include:

## Required

```text
Incident Header
Timeline
Genome Panel
Similar Incidents
Evidence Graph
Report Export
```

---

## Optional

```text
ATT&CK Matrix
Analyst Notes
Advanced Filters
```

---

# UI Component Mapping

| Component         | Technology             |
| ----------------- | ---------------------- |
| Timeline          | vis-timeline           |
| Evidence Graph    | React Flow             |
| Genome Viewer     | Custom React Component |
| Similar Incidents | MUI Cards              |
| Report Export     | Backend PDF API        |

---

# Success Criteria

An analyst should be able to answer:

## What happened?

Timeline

---

## What behavior occurred?

Genome

---

## Have we seen this before?

Similar Incidents

---

## Why does the system believe that?

Evidence Graph + Evidence Details

---

# ChronicleX Workspace Thesis

Traditional platforms require analysts to navigate multiple dashboards.

ChronicleX provides a single investigation workspace that connects:

```text
Evidence
↓
Behavior
↓
History
```

The workspace is designed to make historical incident knowledge immediately accessible during active investigations. 
