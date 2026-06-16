# Data Model

## Version

1.0

---

# Overview

ChronicleX stores cyber incidents as structured attack genomes.

The data model is designed around five core concepts:

```text
Incident
├── Events
├── Entities
├── Techniques
├── Genome
├── Similarity Results
└── Reports
```

---

# Entity Relationship Diagram

```text
Incident
    │
    ├── Events
    │      │
    │      ├── Entities
    │      └── ATT&CK Techniques
    │
    ├── Genome Versions
    │
    ├── Evidence Graph
    │
    ├── Similarity Matches
    │
    └── Reports
```

---

# Core Tables

## incidents

Stores investigation cases.

### Schema

```sql
CREATE TABLE incidents (
    incident_id UUID PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    description TEXT,
    severity VARCHAR(50),
    status VARCHAR(50),
    created_at TIMESTAMP NOT NULL,
    updated_at TIMESTAMP NOT NULL
);
```

### Example

```json
{
  "incident_id": "inc-001",
  "title": "Credential Theft Investigation",
  "severity": "high",
  "status": "active"
}
```

---

# events

Stores normalized telemetry.

### Schema

```sql
CREATE TABLE events (
    event_id UUID PRIMARY KEY,
    incident_id UUID REFERENCES incidents(incident_id),

    timestamp TIMESTAMP NOT NULL,

    source VARCHAR(50) NOT NULL,

    event_type VARCHAR(100) NOT NULL,

    entity_value TEXT,

    raw_data JSONB,

    created_at TIMESTAMP NOT NULL
);
```

### Sources

```text
sysmon
suricata
wazuh
auditd
zeek
manual
```

### Example

```json
{
  "event_id": "evt-001",
  "source": "sysmon",
  "event_type": "process_creation",
  "entity_value": "powershell.exe"
}
```

---

# entities

Stores extracted artifacts.

### Schema

```sql
CREATE TABLE entities (
    entity_id UUID PRIMARY KEY,

    incident_id UUID REFERENCES incidents(incident_id),

    entity_type VARCHAR(50) NOT NULL,

    value TEXT NOT NULL,

    first_seen TIMESTAMP,

    last_seen TIMESTAMP
);
```

---

## Supported Entity Types

```text
process
file
hash
ip
domain
user
host
registry
technique
```

---

## Example

```json
{
  "entity_type": "process",
  "value": "powershell.exe"
}
```

---

# attack_techniques

Stores ATT&CK mappings.

### Schema

```sql
CREATE TABLE attack_techniques (
    technique_mapping_id UUID PRIMARY KEY,

    incident_id UUID REFERENCES incidents(incident_id),

    event_id UUID REFERENCES events(event_id),

    technique_id VARCHAR(20) NOT NULL,

    technique_name TEXT NOT NULL,

    confidence FLOAT DEFAULT 1.0,

    created_at TIMESTAMP NOT NULL
);
```

### Example

```json
{
  "technique_id": "T1059",
  "technique_name": "Command and Scripting Interpreter",
  "confidence": 0.95
}
```

---

# genomes

Stores genome metadata.

### Schema

```sql
CREATE TABLE genomes (
    genome_id UUID PRIMARY KEY,

    incident_id UUID REFERENCES incidents(incident_id),

    current_version INTEGER NOT NULL,

    confidence FLOAT,

    created_at TIMESTAMP NOT NULL,

    updated_at TIMESTAMP NOT NULL
);
```

---

# genome_versions

Stores version history.

### Schema

```sql
CREATE TABLE genome_versions (
    genome_version_id UUID PRIMARY KEY,

    genome_id UUID REFERENCES genomes(genome_id),

    version INTEGER NOT NULL,

    sequence JSONB NOT NULL,

    created_at TIMESTAMP NOT NULL
);
```

---

## Example

```json
{
  "version": 3,
  "sequence": [
    "T1566",
    "T1059",
    "T1003",
    "T1021"
  ]
}
```

---

# genome_entities

Associates entities with genome versions.

### Schema

```sql
CREATE TABLE genome_entities (
    genome_entity_id UUID PRIMARY KEY,

    genome_version_id UUID REFERENCES genome_versions(genome_version_id),

    entity_id UUID REFERENCES entities(entity_id)
);
```

---

# evidence_references

Maintains chain of custody.

### Schema

```sql
CREATE TABLE evidence_references (
    evidence_id UUID PRIMARY KEY,

    incident_id UUID REFERENCES incidents(incident_id),

    event_id UUID REFERENCES events(event_id),

    source VARCHAR(50),

    source_reference TEXT,

    collected_at TIMESTAMP
);
```

---

## Example

```json
{
  "source": "sysmon",
  "source_reference": "event-12345"
}
```

---

# graph_nodes

Stores graph nodes.

### Schema

```sql
CREATE TABLE graph_nodes (
    node_id UUID PRIMARY KEY,

    incident_id UUID REFERENCES incidents(incident_id),

    node_type VARCHAR(50),

    label TEXT
);
```

---

# graph_edges

Stores graph relationships.

### Schema

```sql
CREATE TABLE graph_edges (
    edge_id UUID PRIMARY KEY,

    incident_id UUID REFERENCES incidents(incident_id),

    source_node UUID REFERENCES graph_nodes(node_id),

    target_node UUID REFERENCES graph_nodes(node_id),

    relationship VARCHAR(100)
);
```

---

## Supported Relationships

```text
spawned_by
executed
connected_to
accessed
downloaded
mapped_to
observed_at
```

---

# similarity_matches

Stores similarity results.

### Schema

```sql
CREATE TABLE similarity_matches (
    similarity_id UUID PRIMARY KEY,

    source_incident UUID REFERENCES incidents(incident_id),

    target_incident UUID REFERENCES incidents(incident_id),

    genome_score FLOAT,

    entity_score FLOAT,

    final_score FLOAT,

    calculated_at TIMESTAMP
);
```

---

## Example

```json
{
  "source_incident": "inc-001",
  "target_incident": "inc-012",
  "genome_score": 0.91,
  "entity_score": 0.78,
  "final_score": 0.87
}
```

---

# reports

Stores generated reports.

### Schema

```sql
CREATE TABLE reports (
    report_id UUID PRIMARY KEY,

    incident_id UUID REFERENCES incidents(incident_id),

    report_type VARCHAR(50),

    file_path TEXT,

    generated_at TIMESTAMP
);
```

---

# analyst_notes

Stores investigator annotations.

### Schema

```sql
CREATE TABLE analyst_notes (
    note_id UUID PRIMARY KEY,

    incident_id UUID REFERENCES incidents(incident_id),

    author VARCHAR(100),

    note TEXT,

    created_at TIMESTAMP
);
```

---

# Audit Tables

## audit_log

Tracks important actions.

### Schema

```sql
CREATE TABLE audit_log (
    audit_id UUID PRIMARY KEY,

    action VARCHAR(255),

    actor VARCHAR(255),

    target_id UUID,

    timestamp TIMESTAMP
);
```

---

## Logged Actions

```text
INCIDENT_CREATED
TELEMETRY_UPLOADED
GENOME_GENERATED
SIMILARITY_RUN
REPORT_GENERATED
NOTE_CREATED
```

---

# Indexing Strategy

## incidents

```sql
CREATE INDEX idx_incidents_status
ON incidents(status);
```

---

## events

```sql
CREATE INDEX idx_events_incident
ON events(incident_id);

CREATE INDEX idx_events_timestamp
ON events(timestamp);
```

---

## entities

```sql
CREATE INDEX idx_entities_type
ON entities(entity_type);

CREATE INDEX idx_entities_value
ON entities(value);
```

---

## attack_techniques

```sql
CREATE INDEX idx_technique_id
ON attack_techniques(technique_id);
```

---

## similarity_matches

```sql
CREATE INDEX idx_similarity_source
ON similarity_matches(source_incident);

CREATE INDEX idx_similarity_target
ON similarity_matches(target_incident);
```

---

# Data Lifecycle

## Phase 1

Telemetry Ingested

```text
Raw Logs
↓
Events
```

---

## Phase 2

Behavior Reconstruction

```text
Events
↓
ATT&CK Techniques
↓
Genome
```

---

## Phase 3

Knowledge Generation

```text
Genome
↓
Similarity Search
↓
Historical Matches
```

---

## Phase 4

Investigation Output

```text
Genome
↓
Report
```

---

# MVP Required Tables

If time becomes critical, the platform can function with only:

```text
incidents
events
entities
attack_techniques
genomes
genome_versions
similarity_matches
reports
```

Everything else can be added later.

---

# Design Philosophy

ChronicleX treats incidents as first-class objects.

Traditional systems store:

```text
Events
Alerts
Logs
```

ChronicleX stores:

```text
Incident
↓
Genome
↓
Institutional Memory
```

The database exists to preserve and compare attacker behavior, not merely archive telemetry. 
