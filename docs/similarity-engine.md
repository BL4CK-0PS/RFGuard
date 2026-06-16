# Similarity Engine

## Version

1.0

---

# Overview

The Similarity Engine is responsible for comparing cyber incidents and identifying historically similar attacks.

ChronicleX treats incidents as attack genomes.

Similarity is calculated by comparing:

1. Behavioral similarity
2. Entity similarity

The engine provides explainable similarity scores that allow analysts to understand why incidents are considered related.

---

# Purpose

The Similarity Engine enables:

* Historical incident retrieval
* Investigation acceleration
* Institutional memory reuse
* Pattern discovery

---

# Design Principles

## Behavior First

Behavioral similarity is more important than infrastructure similarity.

Example:

```text
Same TTPs
Different IPs
```

should still score highly.

---

## Explainable

Every score must be decomposable.

Analysts must understand:

* What matched
* What differed
* Why a score was assigned

---

## Deterministic

Identical inputs must produce identical outputs.

---

## ATT&CK-Centric

Behavioral similarity is based primarily on ATT&CK technique sequences.

---

# Similarity Architecture

```text
Incident A
      │
      ▼

Attack Genome
      │
      ▼

Similarity Engine

      ▲
      │

Attack Genome

Incident B
```

---

# Similarity Components

## Final Score

The overall similarity score consists of:

```text
Behavior Similarity
+
Entity Similarity
```

---

## Weighting

```text
Behavior Similarity  70%
Entity Similarity    30%
```

---

# Behavioral Similarity

## Purpose

Measure similarity between attack genomes.

---

## Input

Incident A

```text
T1566
T1059
T1003
T1021
```

Incident B

```text
T1566
T1059
T1003
T1078
```

---

# Genome Comparison

ChronicleX compares:

```text
Technique Sequence
```

not raw events.

---

# Sequence Similarity

## Method

SequenceMatcher

Python:

```python
from difflib import SequenceMatcher
```

---

## Example

```text
A:
[T1566,T1059,T1003,T1021]

B:
[T1566,T1059,T1003,T1078]
```

---

## Output

```text
0.75
```

---

# Longest Common Subsequence

## Purpose

Identify shared attack path.

---

## Example

```text
A:
T1566
T1059
T1003
T1021

B:
T1566
T1059
T1003
T1078
```

Shared:

```text
T1566
T1059
T1003
```

---

# Shared Technique Ratio

Formula:

```text
Shared Techniques
------------------
Total Techniques
```

---

## Example

```text
3 / 4

= 0.75
```

---

# Behavioral Similarity Formula

```python
behavior_score = (
    0.5 * sequence_score
    +
    0.5 * shared_technique_score
)
```

---

# Entity Similarity

## Purpose

Measure overlap between artifacts.

---

## Supported Entities

```text
Processes
Users
IPs
Domains
Hashes
Hosts
```

---

# Jaccard Similarity

## Formula

```text
Intersection
------------
Union
```

---

## Example

Incident A

```text
powershell.exe
lsass.exe
10.0.0.5
```

Incident B

```text
powershell.exe
lsass.exe
10.0.0.7
```

---

Intersection

```text
powershell.exe
lsass.exe
```

---

Union

```text
powershell.exe
lsass.exe
10.0.0.5
10.0.0.7
```

---

Score

```text
2 / 4

= 0.50
```

---

# Entity Categories

Each entity category is scored independently.

---

## Processes

Examples:

```text
powershell.exe
cmd.exe
lsass.exe
```

---

## Users

Examples:

```text
administrator
john
```

---

## IP Addresses

Examples:

```text
10.0.0.5
192.168.1.10
```

---

## Domains

Examples:

```text
evil-domain.com
malicious.org
```

---

## Hashes

Examples:

```text
SHA256
MD5
```

---

# Entity Score Formula

```python
entity_score = (
    process_score +
    user_score +
    ip_score +
    domain_score +
    hash_score
) / 5
```

---

# Final Similarity Formula

```python
final_score = (
    0.7 * behavior_score
    +
    0.3 * entity_score
)
```

---

# Example Calculation

## Behavioral Score

```text
0.90
```

---

## Entity Score

```text
0.80
```

---

## Final Score

```text
(0.7 × 0.90)
+
(0.3 × 0.80)

=
0.87
```

---

# Similarity Categories

## Very High

```text
0.90 - 1.00
```

Meaning:

Likely same attack pattern.

---

## High

```text
0.75 - 0.89
```

Meaning:

Strong behavioral overlap.

---

## Medium

```text
0.50 - 0.74
```

Meaning:

Partial overlap.

---

## Low

```text
0.25 - 0.49
```

Meaning:

Limited similarity.

---

## Very Low

```text
0.00 - 0.24
```

Meaning:

Different attack behavior.

---

# Similarity Explanation

Every similarity result must include an explanation.

---

## Example Response

```json
{
  "incident_id": "INC-012",
  "score": 0.87,
  "shared_techniques": [
    "T1566",
    "T1059",
    "T1003"
  ],
  "shared_entities": [
    "powershell.exe",
    "lsass.exe"
  ],
  "unique_current": [
    "T1021"
  ],
  "unique_historical": [
    "T1078"
  ]
}
```

---

# Similarity API Output

## Endpoint

```http
GET /incidents/{id}/similar
```

---

## Response

```json
{
  "incident_id": "INC-001",
  "matches": [
    {
      "incident_id": "INC-012",
      "score": 0.87,
      "classification": "HIGH"
    }
  ]
}
```

---

# Ranking

Incidents are sorted by:

```text
Highest Similarity Score
```

Descending.

---

# Result Limits

Default:

```text
Top 5 Matches
```

Maximum:

```text
Top 20 Matches
```

---

# Performance Requirements

## MVP Dataset

Expected:

```text
100-500 Incidents
```

---

## Query Time

Target:

```text
< 2 Seconds
```

---

# Future Improvements

## Genome Embeddings

Represent genomes as vectors.

Purpose:

```text
Faster Search
```

---

## Graph Similarity

Compare evidence graphs.

Purpose:

```text
Structural Similarity
```

---

## Campaign Detection

Identify related incidents.

Purpose:

```text
Threat Clustering
```

---

# Explicit Non-Goals

The MVP does not include:

```text
Machine Learning
Neural Networks
GNNs
LLMs
Threat Attribution
```

---

# Success Criteria

For any similarity result, an analyst must be able to answer:

## Why did these incidents match?

Shared ATT&CK techniques.

---

## What evidence overlaps?

Shared entities.

---

## What differs?

Unique techniques and entities.

---

## Can I verify the result?

Yes.

All similarity calculations are deterministic and evidence-backed.

---

# ChronicleX Similarity Thesis

Most security tools compare indicators.

ChronicleX compares behavior.

Instead of asking:

```text
Have we seen this IP before?
```

ChronicleX asks:

```text
Have we seen this attack behavior before?
```

The Similarity Engine is the mechanism that transforms attack genomes into reusable institutional memory. 
