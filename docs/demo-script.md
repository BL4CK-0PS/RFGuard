# Demo Script

## ChronicleX: Cyber Incident Genome Platform

Tagline:

> The Black Box for Cyber Attacks

---

# Demo Goal

Demonstrate that cyber incidents can be transformed into reusable attack genomes and compared against historical incidents.

By the end of the demo judges should understand:

1. An attack occurred.
2. ChronicleX reconstructed attacker behavior.
3. ChronicleX generated an attack genome.
4. ChronicleX found similar historical incidents.
5. ChronicleX reused prior investigation knowledge.

---

# Demo Environment

## Infrastructure

* Docker Compose
* React Frontend
* FastAPI Backend
* PostgreSQL
* Wazuh
* Sysmon
* Suricata

---

## Attack Scenario

Credential Theft + Lateral Movement

ATT&CK Chain:

```text
T1566  Phishing
↓
T1059  PowerShell Execution
↓
T1003  Credential Dumping
↓
T1021  Remote Services
```

---

## Historical Cases

Pre-load three incidents.

### Case-12

```text
T1566
↓
T1059
↓
T1003
↓
T1021
↓
T1078
```

Outcome:

Domain Compromise

---

### Case-03

```text
T1566
↓
T1059
↓
T1041
```

Outcome:

Data Exfiltration

---

### Case-19

```text
T1059
↓
T1003
↓
T1021
```

Outcome:

Credential Theft

---

# Demo Timeline

Total Time:

5 Minutes

---

# Opening (30 Seconds)

## Slide

Display title slide.

Narration:

"Security teams store millions of events, but very little institutional memory."

"Every new incident often requires repeating analysis that has already been performed in previous investigations."

"ChronicleX solves this by transforming incidents into reusable attack genomes."

---

# Phase 1: Attack Happens

Duration:

45 Seconds

---

## Show Lab

Display attack simulation.

Examples:

* OWASP Juice Shop
* Windows VM
* Test Environment

---

## Explain

"We simulate a phishing attack that results in PowerShell execution, credential dumping, and lateral movement."

---

## Show Telemetry

Display incoming events.

Examples:

```text
powershell.exe started

lsass.exe accessed

network connection established
```

---

## Key Message

"ChronicleX collects evidence from host and network telemetry."

---

# Phase 2: Timeline Reconstruction

Duration:

45 Seconds

---

## Navigate

Open Incident Timeline.

Display:

```text
09:01 Email Opened

09:05 PowerShell Execution

09:08 Credential Dump

09:10 Lateral Movement
```

---

## Explain

"Rather than viewing isolated logs, analysts see the reconstructed attack timeline."

---

## Key Message

"Events become investigation evidence."

---

# Phase 3: ATT&CK Mapping

Duration:

45 Seconds

---

## Open ATT&CK View

Display mapped techniques.

Example:

```text
PowerShell
↓
T1059

Credential Dumping
↓
T1003

Remote Services
↓
T1021
```

---

## Explain

"ChronicleX converts evidence into standardized ATT&CK behavior."

---

## Key Message

"Behavior is more reusable than raw telemetry."

---

# Phase 4: Genome Generation

Duration:

60 Seconds

---

## Click Generate Genome

Display genome creation.

Result:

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

## Pause

Let judges look.

This is the most important screen.

Do not rush.

---

## Explain

"This sequence becomes the attack genome."

"The genome is the behavioral fingerprint of the incident."

---

## Key Message

"ChronicleX stores incidents as behavior, not just events."

---

# Phase 5: Similarity Search

Duration:

60 Seconds

---

## Click Similar Cases

Display results.

Example:

```text
Case-12
87%

Case-03
82%

Case-19
76%
```

---

## Open Case-12

Display comparison.

Current:

```text
T1566
T1059
T1003
T1021
```

Historical:

```text
T1566
T1059
T1003
T1021
T1078
```

---

## Explain

"The platform found a highly similar historical incident."

"The analyst can immediately review previous findings and outcomes."

---

## Key Message

"This is institutional memory in action."

---

# Phase 6: Evidence Graph

Duration:

30 Seconds

---

## Open Graph

Display relationships.

Example:

```text
User
 ↓
PowerShell
 ↓
LSASS
 ↓
Credential Access
```

---

## Explain

"Analysts can investigate evidence supporting every genome stage."

---

## Key Message

"Every behavioral conclusion remains traceable to evidence."

---

# Phase 7: Report Generation

Duration:

20 Seconds

---

## Click Export Report

Generate PDF.

Show:

```text
Incident Summary
Timeline
ATT&CK Matrix
Genome
Similar Cases
```

---

## Explain

"ChronicleX automatically generates investigation documentation."

---

# Closing

Duration:

30 Seconds

---

## Final Statement

Traditional Security Platforms:

```text
Store Events
```

ChronicleX:

```text
Stores Incidents
```

---

## Final Slide

```text
Telemetry
↓
Evidence
↓
Behavior
↓
Genome
↓
Institutional Memory
```

---

## Closing Line

"Instead of re-analyzing attacks from scratch, analysts can investigate new incidents using the evidence and knowledge of previous ones."

---

# Demo Failure Plan

If telemetry breaks:

Show pre-loaded incident.

---

If similarity search breaks:

Show cached results.

---

If ATT&CK mapping fails:

Load saved genome.

---

If report generation fails:

Show pre-generated report.

---

# Judge Questions

## Why not Splunk?

Splunk stores and searches events.

ChronicleX stores incidents as reusable attack genomes.

---

## Why not Timesketch?

Timesketch reconstructs investigations.

ChronicleX compares investigations across time.

---

## Why ATT&CK?

ATT&CK provides a standardized behavioral language.

---

## Where is the AI?

ChronicleX intentionally prioritizes explainability and evidence traceability over black-box predictions.

---

# Demo Success Criteria

A judge should be able to explain ChronicleX in one sentence:

> "It turns cyber incidents into attack genomes and finds similar historical attacks so analysts can reuse prior investigation knowledge." 
