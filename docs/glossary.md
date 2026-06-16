# Glossary

## Version

1.0

---

# Purpose

This document defines the terminology used throughout ChronicleX.

All project documentation, APIs, reports, and presentations should use these definitions consistently.

---

# A

## ATT&CK

MITRE ATT&CK is a globally recognized knowledge base of adversary tactics, techniques, and procedures (TTPs).

ChronicleX uses ATT&CK techniques as the behavioral vocabulary for constructing attack genomes.

Example:

```text
T1059
Command and Scripting Interpreter
```

---

## ATT&CK Mapping

The process of converting security events into ATT&CK techniques.

Example:

```text
powershell.exe
↓
T1059
```

---

## Analyst

A user investigating incidents using ChronicleX.

Responsibilities:

* Review evidence
* Generate genomes
* Compare incidents
* Export reports

---

# B

## Behavioral Similarity

The degree to which two incidents exhibit the same sequence of ATT&CK techniques.

Example:

```text
Incident A

T1566
T1059
T1003

Incident B

T1566
T1059
T1003
T1021
```

These incidents have high behavioral similarity.

---

# C

## Case

A security investigation managed within ChronicleX.

Synonyms:

```text
Incident
Investigation
Case
```

For consistency, ChronicleX primarily uses the term:

```text
Incident
```

---

## Chain of Custody

The ability to trace derived information back to original evidence.

ChronicleX maintains chain of custody through evidence references.

---

## ChronicleX

A Cyber Incident Genome Platform that transforms cyber incidents into reusable attack genomes.

Tagline:

```text
The Black Box for Cyber Attacks
```

---

## Core Genome

The ordered ATT&CK technique sequence representing attacker behavior.

Example:

```text
T1566
↓
T1059
↓
T1003
↓
T1021
```

The Core Genome does not include entities.

---

# D

## DFIR

Digital Forensics and Incident Response.

The discipline focused on:

* Evidence collection
* Incident investigation
* Timeline reconstruction
* Root cause analysis

ChronicleX is designed primarily for DFIR workflows.

---

# E

## Entity

An observable artifact associated with an incident.

Examples:

```text
Process
File
User
IP Address
Domain
Hash
Host
```

---

## Entity Similarity

The similarity between incidents based on shared entities.

Example:

```text
Shared IPs
Shared Hashes
Shared Domains
```

---

## Evidence

Raw or processed data supporting an investigation.

Examples:

```text
Sysmon Event
Suricata Alert
Wazuh Event
Auditd Log
```

---

## Evidence Graph

A graph representation of relationships between entities.

Node Types:

```text
Process
User
Host
IP
Domain
Hash
Technique
```

---

## Event

A normalized security observation.

Example:

```json
{
  "event_type": "process_creation",
  "entity": "powershell.exe"
}
```

Events are the smallest unit of information in ChronicleX.

---

## Event Normalization

The process of converting heterogeneous telemetry into a common schema.

---

# G

## Genome

A structured representation of attacker behavior.

A genome consists of:

```text
Technique Sequence
Entities
Evidence References
Metadata
Version Information
```

---

## Genome Extraction

The process of constructing an attack genome from ATT&CK-mapped evidence.

---

## Genome Version

A specific revision of an attack genome.

Example:

Version 1

```text
T1566 → T1059
```

Version 2

```text
T1566 → T1059 → T1003
```

---

# H

## Historical Incident

A previously investigated incident stored within ChronicleX.

Historical incidents are used for:

* Similarity matching
* Knowledge reuse
* Training

---

# I

## Incident

A collection of evidence representing a security event under investigation.

An incident contains:

```text
Events
Entities
Genome
Evidence Graph
Reports
```

---

## Incident Replay

The reconstruction of attacker activity using timelines, genomes, and evidence.

---

## Institutional Memory

Organizational knowledge preserved across investigations.

ChronicleX's primary objective is preserving institutional memory.

---

# J

## Jaccard Similarity

A set-based similarity metric.

Used for:

```text
Entity Comparison
```

Formula:

```text
Intersection
------------
Union
```

---

# L

## Levenshtein Distance

A sequence comparison algorithm.

Used to compare attack genomes.

Measures the minimum number of edits required to transform one sequence into another.

---

# M

## MITRE ATT&CK

See:

```text
ATT&CK
```

---

# N

## Node

A graph object representing an entity.

Examples:

```text
Process
IP
Hash
User
Technique
```

---

# O

## Outcome

The final observed result of an incident.

Examples:

```text
Credential Theft
Data Exfiltration
Domain Compromise
Ransomware Execution
```

---

# P

## Process

An executable running on a system.

Examples:

```text
powershell.exe
cmd.exe
lsass.exe
explorer.exe
```

---

# R

## Replay

The ability to reconstruct and visualize an incident timeline.

---

## Report

A generated investigation document.

Includes:

```text
Timeline
ATT&CK Techniques
Genome
Evidence
Similar Cases
```

---

# S

## Sequence Similarity

The similarity between two ATT&CK technique sequences.

Example:

```text
Genome A

T1566
T1059
T1003

Genome B

T1566
T1059
T1003
T1021
```

---

## Similarity Engine

The component responsible for comparing incidents.

Uses:

```text
Sequence Similarity
+
Entity Similarity
```

---

## Similarity Score

Numerical value representing incident similarity.

Range:

```text
0.0 - 1.0
```

Example:

```text
0.87
```

---

## Sysmon

Microsoft Sysinternals System Monitor.

Used to collect:

```text
Process Activity
Network Connections
File Events
Registry Events
```

---

# T

## Tactic

A high-level ATT&CK objective.

Examples:

```text
Initial Access
Execution
Credential Access
Lateral Movement
```

---

## Technique

A specific ATT&CK behavior.

Examples:

```text
T1566
T1059
T1003
T1021
```

---

## Telemetry

Security data collected from hosts and networks.

Sources:

```text
Sysmon
Suricata
Wazuh
Auditd
Zeek
```

---

## Timeline

Chronological ordering of investigation events.

Example:

```text
09:01 Email Opened
09:05 PowerShell Execution
09:08 Credential Dumping
09:10 Lateral Movement
```

---

## TTP

Tactics, Techniques, and Procedures.

Used to describe adversary behavior.

---

# U

## Unmapped Event

An event that cannot be associated with an ATT&CK technique.

Unmapped events remain stored as evidence.

---

# V

## Version History

A record of genome evolution during an investigation.

Used to track newly discovered attacker behavior.

---

# W

## Wazuh

An open-source security monitoring platform.

Used within ChronicleX for:

```text
Log Collection
Detection
ATT&CK Enrichment
```

---

# Z

## Zeek

An open-source network security monitoring platform.

May be used as an alternative telemetry source.

---

# Key ChronicleX Definitions

The following terms are fundamental to the platform:

| Term                 | Definition                           |
| -------------------- | ------------------------------------ |
| Incident             | Security case under investigation    |
| Event                | Individual normalized observation    |
| Technique            | ATT&CK behavior                      |
| Genome               | Structured behavioral representation |
| Core Genome          | Ordered ATT&CK sequence only         |
| Entity               | Observable artifact                  |
| Evidence Graph       | Relationship graph of entities       |
| Similarity Score     | Comparison result between incidents  |
| Replay               | Reconstruction of attack progression |
| Institutional Memory | Historical investigative knowledge   |

---

# ChronicleX Thesis

Traditional security platforms store:

```text
Events
Logs
Alerts
```

ChronicleX stores:

```text
Behavior
↓
Genome
↓
Institutional Memory
```

The Attack Genome is the central concept that transforms investigations from isolated activities into reusable organizational knowledge. 
