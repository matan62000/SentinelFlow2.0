# SentinelFlow

### Locate | Assess | Recover | Continue

**Smart City Cyber Defense, Automated Incident Response & Operational Continuity Platform**

---

## 01 — Project Overview

SentinelFlow is a cybersecurity proof of concept designed to detect, investigate, assess, contain and recover from suspected coordinated cyber incidents targeting smart city infrastructure.

Unlike conventional monitoring systems that primarily focus on detection and alert generation, SentinelFlow addresses the broader incident response lifecycle, with operational continuity as a central objective.

The platform combines rule-based detection, automated response agents, infrastructure dependency analysis, risk assessment, access control and controlled recovery mechanisms within a unified security command center.

**Protect the city without stopping the city.**

## 02 — Core Objectives

- Detect suspicious activity across interconnected municipal infrastructure.
- Distinguish potential cybersecurity incidents from operational faults.
- Assess incident severity and potential infrastructure impact.
- Correlate security events across multiple municipal assets.
- Reduce incident response time through automated workflows.
- Preserve essential services through containment and backup activation.
- Support controlled infrastructure and database recovery.
- Maintain human oversight and operational accountability.

## 03 — System Architecture

SentinelFlow follows a modular, agent-oriented architecture.

```text
Municipal Infrastructure
          |
Sensors & Telemetry Sources
          |
      Log Agent
          |
    FastAPI Backend
          |
    Detection Engine
          |
    Decision Agent
          |
    Risk & Correlation
          |
   Impact Assessment
          |
     Action Agent
          |
 Containment & Failover
          |
   DB-Recover Agent
          |
 Recovery Verification
          |
  Continuity Engine
          |
 React Command Center
```

The architecture separates detection, assessment, response and recovery into dedicated components, supporting modular development and future infrastructure integration.

## 04 — Agent-Based Automation

### Log Agent

Responsible for collecting and processing telemetry and security events.

- Log ingestion
- Telemetry processing
- Anomaly identification
- Event normalization
- Security monitoring

### Decision Agent

Responsible for investigating and assessing suspicious events.

- Rule-based classification
- Cross-infrastructure correlation
- Risk assessment
- Operational fault differentiation
- Response recommendations
- Potential blast radius analysis

### Action Agent

Responsible for executing authorized response workflows according to predefined security policies.

- Infrastructure containment
- Primary service isolation
- Backup service activation
- Response execution
- Service status verification

### DB-Recover Agent

Responsible for supporting controlled database and infrastructure recovery.

- Database integrity verification
- Snapshot validation
- Controlled restoration
- Recovery verification
- Primary service restoration
- Return to normal operations

## 05 — Risk Assessment

SentinelFlow uses a weighted, deterministic risk assessment mechanism.

```text
R = min(100, Σ(wᵢ × xᵢ))
```

Where:

- R represents the final risk score.
- wᵢ represents the predefined weight of an indicator.
- xᵢ represents the presence or value of that indicator.
- The final risk score is capped at 100.

The response policy considers risk severity, classification confidence and operational continuity.

The risk score represents an operational security assessment, not a statistical probability of an attack.

## 06 — Monitored Infrastructure

| Domain | Asset ID | Infrastructure |
|---|---|---|
| Municipal IT | IT-001 | Municipal Core Server |
| Traffic | TRF-001 | Traffic Control Center |
| Traffic | TRF-002 | Junction Controller |
| CCTV | CAM-001 | CCTV Control Center |
| CCTV | CAM-002 | Junction Camera |
| IoT | IOT-001 | Municipal IoT Gateway |
| IoT | IOT-002 | Environmental Sensor |
| Water | WTR-001 | Water Control Center |

Infrastructure dependencies are represented within the system to support incident correlation, impact assessment and recovery prioritization.

## 07 — Security Command Center

The centralized dashboard provides visibility into the incident response lifecycle.

- Real-time security monitoring
- Live security events
- Infrastructure status
- Risk and severity visualization
- Incident investigation
- Infrastructure dependency mapping
- Potential blast radius analysis
- Response action history
- Recovery progress
- Operational continuity history
- Infrastructure availability
- Field task management
- Role-based workspaces

## 08 — Identity & Access Management

SentinelFlow implements role-based access control (RBAC) to separate administrative, security and operational responsibilities.

| Role | Responsibility |
|---|---|
| System Administrator | System administration, user management and asset assignment |
| SOC Analyst | Incident investigation, response management and operational oversight |
| Asset Operator | Assigned asset monitoring and operational assistance |
| Asset Owner | Assigned asset visibility and response progress monitoring |

Security mechanisms include:

- JWT-based authentication
- Argon2 password hashing
- Token expiration
- Role-based authorization
- Asset-scoped access control
- Agent API key authentication
- Authenticated dashboard communication
- Restricted administrative endpoints
- Human oversight of critical response workflows

## 09 — Operational Continuity & Recovery

SentinelFlow is designed around the principle that cybersecurity response should minimize disruption to essential municipal services.

The recovery architecture supports:

- Primary and backup service configurations
- Controlled service isolation
- Backup activation
- Database synchronization
- Recovery snapshots
- SHA-256 integrity verification
- SQLite integrity checks
- Controlled database restoration
- Recovery status verification

Physical infrastructure behavior is represented through simulation and local laboratory services.

## 10 — Incident Response Lifecycle

```text
Detect
  ↓
Investigate
  ↓
Assess Risk
  ↓
Contain
  ↓
Activate Backup
  ↓
Verify
  ↓
Recover
  ↓
Close Incident
```

Automated actions are governed by predefined policies, authorization requirements and verification mechanisms.

## 11 — Technology Stack

| Layer | Technology |
|---|---|
| Backend | Python, FastAPI, Uvicorn |
| Frontend | React, TypeScript, Vite |
| UI | Tailwind CSS, Recharts |
| Database | SQLite |
| Authentication | JWT, Argon2 |
| Automation | Python-based agents |
| Integrity Verification | SHA-256 |
| Containerization | Docker, Docker Compose |
| Version Control | Git, GitHub |
| Development Environment | Linux |

## 12 — Installation & Execution

### Prerequisites

- Python 3
- Node.js and npm
- Docker
- Docker Compose
- Git
- Required environment variables and authentication credentials

### Clone Repository

```bash
git clone -b sentinelflow-final https://github.com/matan62000/0dayproject.git

cd 0dayproject
```

### Start Backend

```bash
sudo docker compose up -d --build backend
```

Backend API:

```text
http://localhost:8000
```

API documentation:

```text
http://localhost:8000/docs
```

### Start Frontend

```bash
cd frontend
npm ci
npm run dev
```

Security Command Center:

```text
http://localhost:5173
```

### Run City Telemetry Simulator

From the project root, activate the configured Python virtual environment and run:

```bash
python simulator/city_telemetry_simulator.py
```

Additional laboratory services and response executors may require separate initialization and configuration.

## 13 — Demonstration Scenarios

The platform supports controlled demonstrations of municipal cybersecurity and operational incidents, including:

- Normal municipal activity
- Suspected coordinated cyber incidents
- Isolated infrastructure faults
- False-positive investigation
- Cascading infrastructure failures
- Infrastructure containment
- Backup activation
- Controlled recovery

### Expected Coordinated Incident Results

| Stage | Operational Continuity |
|---|---:|
| Initial State | 100% |
| Incident Impact | 48.48% |
| Traffic Backup Activation | 63.64% |
| CCTV Recovery | 84.85% |
| Water Recovery | 100% |

These values represent expected results within the configured simulation model and are not measurements of real municipal infrastructure.

## 14 — Engineering Principles

- Modular architecture
- Separation of responsibilities
- Deterministic response policies
- Least privilege
- Defense in depth
- Human oversight
- Infrastructure resilience
- Business and operational continuity
- Controlled recovery
- Security accountability

## 15 — Limitations & Disclaimer

SentinelFlow is a research, educational and cybersecurity engineering proof of concept.

- The platform is not a certified production cybersecurity solution.
- Municipal telemetry and attack scenarios are synthetic or laboratory-based.
- Detection relies on predefined rules and thresholds in the rule-based detection pipeline.
- Event correlation does not establish definitive attacker attribution.
- Optional experimental classification components require independent evaluation.
- Laboratory containment and recovery do not represent direct control of real municipal infrastructure.
- Certain incident states and histories may rely on in-memory storage.
- Production deployment requires additional security validation, persistence, scalability testing and infrastructure integration.

The platform must only be operated in authorized environments.

## 16 — Project History

**Project:** SentinelFlow  
**Team:** ØDay — Team 15  
**Event:** Beyond Cyber Hackathon 2026  
**Institution:** SCE — Shamoon College of Engineering  
**Final Presentation:** December 3, 2026

Developed as a collaborative cybersecurity engineering project addressing the challenge of protecting interconnected municipal infrastructure while maintaining essential operational services.

## 17 — Original Authorship, Ownership & Intellectual Property

**Matan Buhbut — Creator, Architect & Original Author of SentinelFlow**

SentinelFlow was conceived, architected, written and developed by Matan Buhbut, who takes full responsibility for its original technical implementation, system architecture, source code and engineering design.

Although the project was presented as part of Team ØDay during the Beyond Cyber Hackathon 2026, the original development and implementation were carried out by Matan Buhbut, with other team members providing advisory input, feedback and consultation.

**Copyright © 2026 Matan Buhbut. All rights reserved in his original work.**

Unauthorized copying, reproduction, redistribution, commercial exploitation, removal of attribution or false claims of authorship are strictly prohibited, subject to applicable law and existing licenses.

Any attempt to present this work as one's own without proper authorization or attribution constitutes a serious violation of intellectual property rights, academic integrity and professional ethics.

Respect the work. Respect the author. Respect intellectual property.

Third-party dependencies remain subject to their respective licenses.

---

**Created, engineered and authored by Matan Buhbut.**

**SentinelFlow — 2026.**

## 18 — Mission

**Locate. Assess. Recover. Continue.**

Cybersecurity is not only about stopping an attack.

It is about ensuring that essential services continue to operate when an attack occurs.

**Protect the city without stopping the city.**

---

**SentinelFlow | ØDay | 2026**
