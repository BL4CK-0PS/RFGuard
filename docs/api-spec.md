# ChronicleX API Specification

## Version

v1

Base URL:

```text
/api/v1
```

Content-Type:

```http
application/json
```

---

# Authentication

## POST /auth/login

Authenticate a user.

### Request

```json
{
  "username": "analyst",
  "password": "password"
}
```

### Response

```json
{
  "access_token": "jwt-token",
  "token_type": "bearer"
}
```

---

# Health

## GET /health

Health check endpoint.

### Response

```json
{
  "status": "healthy",
  "version": "1.0.0"
}
```

---

# Incidents

## POST /incidents

Create a new incident.

### Request

```json
{
  "title": "Credential Theft Investigation",
  "description": "Suspicious PowerShell activity detected"
}
```

### Response

```json
{
  "incident_id": "inc-001",
  "status": "created",
  "created_at": "2026-06-16T10:00:00Z"
}
```

---

## GET /incidents

Retrieve all incidents.

### Response

```json
[
  {
    "incident_id": "inc-001",
    "title": "Credential Theft Investigation",
    "status": "active",
    "created_at": "2026-06-16T10:00:00Z"
  }
]
```

---

## GET /incidents/{incident_id}

Retrieve incident details.

### Response

```json
{
  "incident_id": "inc-001",
  "title": "Credential Theft Investigation",
  "status": "active",
  "created_at": "2026-06-16T10:00:00Z",
  "description": "Suspicious PowerShell activity"
}
```

---

## DELETE /incidents/{incident_id}

Delete an incident.

### Response

```json
{
  "status": "deleted"
}
```

---

# Telemetry

## POST /incidents/{incident_id}/telemetry

Upload telemetry events.

### Request

```json
{
  "events": [
    {
      "timestamp": "2026-06-16T10:01:00Z",
      "source": "sysmon",
      "event_type": "process_creation",
      "entity": "powershell.exe"
    }
  ]
}
```

### Response

```json
{
  "status": "accepted",
  "events_ingested": 1
}
```

---

## GET /incidents/{incident_id}/events

Retrieve normalized events.

### Response

```json
[
  {
    "event_id": "evt-001",
    "timestamp": "2026-06-16T10:01:00Z",
    "source": "sysmon",
    "event_type": "process_creation",
    "entity": "powershell.exe"
  }
]
```

---

# ATT&CK Mapping

## POST /incidents/{incident_id}/attack-map

Generate ATT&CK mappings.

### Response

```json
{
  "incident_id": "inc-001",
  "mapped_techniques": [
    {
      "technique_id": "T1059",
      "name": "Command and Scripting Interpreter"
    }
  ]
}
```

---

## GET /incidents/{incident_id}/techniques

Retrieve mapped ATT&CK techniques.

### Response

```json
{
  "incident_id": "inc-001",
  "techniques": [
    {
      "technique_id": "T1566",
      "name": "Phishing"
    },
    {
      "technique_id": "T1059",
      "name": "PowerShell"
    }
  ]
}
```

---

# Genome

## POST /incidents/{incident_id}/genome/generate

Generate attack genome.

### Response

```json
{
  "incident_id": "inc-001",
  "genome_id": "gen-001",
  "version": 1,
  "sequence": [
    "T1566",
    "T1059",
    "T1003",
    "T1021"
  ]
}
```

---

## GET /incidents/{incident_id}/genome

Retrieve attack genome.

### Response

```json
{
  "genome_id": "gen-001",
  "version": 1,
  "sequence": [
    "T1566",
    "T1059",
    "T1003",
    "T1021"
  ]
}
```

---

## GET /incidents/{incident_id}/genome/history

Retrieve genome versions.

### Response

```json
[
  {
    "version": 1,
    "sequence": [
      "T1566",
      "T1059"
    ]
  },
  {
    "version": 2,
    "sequence": [
      "T1566",
      "T1059",
      "T1003"
    ]
  }
]
```

---

# Entities

## GET /incidents/{incident_id}/entities

Retrieve extracted entities.

### Response

```json
{
  "processes": [
    "powershell.exe",
    "lsass.exe"
  ],
  "users": [
    "administrator"
  ],
  "ips": [
    "10.0.0.5"
  ],
  "domains": [
    "evil-domain.com"
  ]
}
```

---

# Evidence Graph

## GET /incidents/{incident_id}/graph

Retrieve evidence graph.

### Response

```json
{
  "nodes": [
    {
      "id": "1",
      "label": "powershell.exe",
      "type": "process"
    }
  ],
  "edges": [
    {
      "source": "1",
      "target": "2",
      "relationship": "spawned"
    }
  ]
}
```

---

# Similarity Engine

## GET /incidents/{incident_id}/similar

Retrieve similar incidents.

### Response

```json
{
  "incident_id": "inc-001",
  "matches": [
    {
      "incident_id": "inc-012",
      "similarity_score": 0.87,
      "matching_techniques": [
        "T1566",
        "T1059",
        "T1003"
      ]
    }
  ]
}
```

---

## GET /incidents/{incident_id}/similar/{target_incident_id}

Compare two incidents.

### Response

```json
{
  "source_incident": "inc-001",
  "target_incident": "inc-012",
  "score": 0.87,
  "shared_techniques": [
    "T1566",
    "T1059",
    "T1003"
  ],
  "unique_source": [
    "T1021"
  ],
  "unique_target": [
    "T1041"
  ]
}
```

---

# Timeline

## GET /incidents/{incident_id}/timeline

Retrieve investigation timeline.

### Response

```json
{
  "incident_id": "inc-001",
  "events": [
    {
      "timestamp": "2026-06-16T10:00:00Z",
      "label": "Phishing Email",
      "technique": "T1566"
    },
    {
      "timestamp": "2026-06-16T10:05:00Z",
      "label": "PowerShell Execution",
      "technique": "T1059"
    }
  ]
}
```

---

# Reports

## POST /incidents/{incident_id}/report

Generate investigation report.

### Request

```json
{
  "format": "pdf"
}
```

### Response

```json
{
  "report_id": "rep-001",
  "status": "generated",
  "download_url": "/reports/rep-001.pdf"
}
```

---

## GET /reports/{report_id}

Retrieve report metadata.

### Response

```json
{
  "report_id": "rep-001",
  "created_at": "2026-06-16T12:00:00Z",
  "format": "pdf"
}
```

---

# Dashboard

## GET /dashboard/overview

Retrieve dashboard statistics.

### Response

```json
{
  "total_incidents": 25,
  "total_genomes": 25,
  "average_similarity_score": 0.72,
  "top_techniques": [
    "T1059",
    "T1003",
    "T1021"
  ]
}
```

---

# Error Responses

## 400 Bad Request

```json
{
  "error": "invalid_request",
  "message": "Missing required field"
}
```

---

## 404 Not Found

```json
{
  "error": "not_found",
  "message": "Incident does not exist"
}
```

---

## 500 Internal Server Error

```json
{
  "error": "internal_error",
  "message": "Unexpected server error"
}
```

---

# MVP Critical Endpoints

The MVP can function with only these endpoints:

```text
POST   /incidents
POST   /incidents/{id}/telemetry
POST   /incidents/{id}/attack-map
POST   /incidents/{id}/genome/generate
GET    /incidents/{id}/genome
GET    /incidents/{id}/similar
GET    /incidents/{id}/timeline
GET    /incidents/{id}/graph
POST   /incidents/{id}/report
```

Everything else is optional. 
