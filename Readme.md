# 🛡️ Rosevelt Smart Security Operations Platform — Project Documentation

> **A Multi-Tenant, Real-Time Security Workforce Management System with Predictive Anomaly Detection**
> BSc Data Science Capstone Project — KCA University, School of Technology

---

## 📋 Project Identity

| Field                | Detail                                      |
| -------------------- | ------------------------------------------- |
| **Project Title**    | Rosevelt Smart Security Operations Platform |
| **Student**          | Francis Rushion Gachuri                     |
| **Admission Number** | 25/00459                                    |
| **Email**            | 2500459@students.kcau.ac.ke                 |
| **Programme**        | Bachelor of Science in Data Science         |
| **Institution**      | KCA University, School of Technology        |
| **Supervisor**       | Dr. Ivy Chela                               |
| **Project Period**   | May 2026 – November 2026                    |
| **Current Status**   | 🟡 In Progress — Semester 1                 |

---

## 🧭 What This Repository Is

This repository is the **single source of truth for all project documentation** produced during the development of the Rosevelt Smart Security Operations Platform. Every formal document — from the initial proposal through to the final thesis — is stored here and linked directly below by project phase.

The platform itself (source code) lives in two separate repositories:

- **`rosevelt-frontend`** — React TypeScript PWA, Admin Dashboard, and Client Portal (Lovable-generated, Vercel-deployed)
- **`rosevelt-backend`** — Supabase migrations, Edge Functions, and Python ML service (Railway-deployed)

---

## 🧠 What the Platform Does

The Rosevelt Smart Security Operations Platform solves a real and documented problem: Kenya's private security sector employs **500,000+ guards** across **500+ licensed companies** generating **KES 60 billion annually** — yet operations remain entirely paper-based. Guard patrols cannot be verified, supervisors have zero real-time visibility, incidents are handwritten with no photographs, and no data-driven mechanism exists to detect deteriorating guard performance.

The platform integrates **10 functional modules** across 3 user surfaces:

| Module                                          | Priority  | Status         |
| ----------------------------------------------- | --------- | -------------- |
| QR Checkpoint Patrol Verification               | Essential | 🔨 In Progress |
| Real-Time Control Room Dashboard (Live GPS Map) | Essential | 🔨 In Progress |
| Incident Reporting with Photo Evidence          | Essential | 🔨 In Progress |
| SOS / Panic Alert System                        | Essential | 🔨 In Progress |
| Geofenced Shift Scheduling                      | Essential | 📐 Designed    |
| Isolation Forest ML Anomaly Detection + SHAP    | Essential | 📐 Designed    |
| M-Pesa Daraja Client Billing                    | Desirable | 📐 Designed    |
| Client Portal (Patrol Proof + Invoices)         | Desirable | 📐 Designed    |
| Equipment & Asset Register                      | Desirable | 📐 Designed    |
| Guard Recruitment & Vetting Pipeline            | Future    | 📋 Planned     |

---

## 🗂️ Document Index

All documents are stored directly in the repository root and grouped below by project phase. Click any document name to open the file.

---

### 📁 01 — Proposal

> **The project proposal** submitted for supervisor approval before development began. Covers the problem statement, objectives, literature review, methodology, budget, and project schedule.

| Document                                                                                                                 | Version | Date         | Status       |
| ------------------------------------------------------------------------------------------------------------------------ | ------- | ------------ | ------------ |
| [Rosevelt_Smart_Security_Operations_Platform_Proposal.docx](./Rosevelt_Smart_Security_Operations_Platform_Proposal.docx) | v1.0    | 22 June 2026 | ✅ Submitted |

**What it contains:**

- Background on Rosevelt Security Services and the Kenyan private security sector
- Five documented operational problem statements with statistics and citations
- Four system objectives and five research objectives
- Literature review of TrackTik, QR-Patrol, and Digital Guard Tour with gap analysis
- Agile-Spiral development methodology
- Full budget breakdown (KES 20,500 total)
- 26-week project schedule with Gantt-style task table
- 12 APA-formatted references

---

### 📁 02 — Requirements

> **The System Requirements Specification (SRS)** defines _what_ the system must do. It is the technical contract between the developer and the client, and the validation baseline for all testing.

| Document                                           | Version | Date         | Status       |
| -------------------------------------------------- | ------- | ------------ | ------------ |
| [Rosevelt_SRS_v1.0.docx](./Rosevelt_SRS_v1.0.docx) | v1.0    | 22 June 2026 | ✅ Submitted |

**What it contains:**

- Purpose, intended audience, and project scope (in-scope and out-of-scope)
- Product perspective with external interfaces table (Daraja, Africa's Talking, Supabase, Leaflet, etc.)
- 10-module feature summary table
- Four user class descriptions (Guard, Supervisor, Admin, Client-Viewer)
- Operating environment per surface (Guard PWA, Admin Dashboard, Client Portal)
- Design and implementation constraints (7 hard constraints)
- **Chapter 3 — System Features:** 10 modules fully specified with Stimulus/Response tables and numbered REQ-[MODULE]-[NUMBER] functional requirements (70+ requirements total)
- Role-based access control permission matrix
- External interface requirements (UI specs, hardware, software, communications)
- Non-functional requirements: 6 performance, 4 safety, 7 security
- Appendix A: Glossary (20 terms)
- 16 APA-formatted references

---

### 📁 03 — Design

> **The Software Design Specification (SDS)** defines _how_ the system is built. It covers four design models: data design, architectural and component-level design, user interface design, and testing strategy.

| Document                                           | Version | Date         | Status       |
| -------------------------------------------------- | ------- | ------------ | ------------ |
| [Rosevelt_SDS_v1.0.docx](./Rosevelt_SDS_v1.0.docx) | v1.0    | 22 July 2026 | ✅ Submitted |

**What it contains:**

- Goals, objectives, and scope ranking table (Essential / Desirable / Future)
- Software context and major constraints (7 architectural constraints)
- **Section 2 — Data Design:** 5 internal data structures (ScanPayload, ValidationResult, SOSPayload, AnomalyScoreResult, FeatureMatrix), 2 global structures (GuardLocationState, RealtimeEventFeed), 2 temporary structures (offline queue, feature matrix), full 15-table database schema
- **Section 3 — Architecture:** 4-layer architecture description, Guard PWA component design with PDL pseudocode, Admin Dashboard component design with SOS handling PDL, interaction diagram (13-step live update sequence), RLS policy SQL examples, data dictionary (5 critical fields), full ERD relationships
- **Section 3.5 — ML Service:** Feature engineering PDL for all 6 features (mean_scan_velocity, checkpoint_skip_rate, shift_completion_rate, mean_gps_accuracy, schedule_deviation_mean, night_shift_compliance_delta), model training PDL (IsolationForest), scoring and SHAP computation PDL
- **Section 4 — UI Design:** Guard PWA screen descriptions (Login, Home/Shift, QR Scan, Incident Filing, SOS), Admin Dashboard screens (Live Map, Scheduling, Anomaly Feed, Incidents), Client Portal screens (Patrol History, Billing), objects-and-actions table, 8 golden rules applied
- **Section 5 — Restrictions:** QR spoofing vulnerability and mitigation, offline SOS limitation, ML cold-start limitation, Realtime dependency, PostGIS SRID constraint
- **Section 6 — Testing:** 10 black-box test cases (BB-01 to BB-10), white-box unit test list, integration test suites, performance bounds table (7 operations), 5 critical components identified
- 14 APA-formatted references

---

### 📁 04 — Build Plan

> **The Build Plan** outlines the implementation roadmap for the whole Rosevelt system. It captures the phased development approach, major workstreams, delivery milestones, and the technical sequence for building the platform end to end.

| Document                                                                     | Version | Date         | Status      |
| ---------------------------------------------------------------------------- | ------- | ------------ | ----------- |
| [Rosevelt_Build_Plan_v1.0 (1).docx](<./Rosevelt_Build_Plan_v1.0%20(1).docx>) | v1.0    | 26 July 2026 | ✅ Prepared |

**What it contains:**

- Overall system build strategy and implementation phases
- Major development workstreams for frontend, backend, database, and ML components
- Delivery milestones for core modules and integration points
- Planning guidance for rollout, testing, and deployment readiness

---

### 📁 05 — Progress

> **The Work in Progress (WIP) document** is the interim academic report submitted to KCA University at the mid-project checkpoint. It consolidates all work completed to date into a single structured document following the KCA School of Technology WIP format.

| Document                                                   | Version | Date         | Status       |
| ---------------------------------------------------------- | ------- | ------------ | ------------ |
| [Rosevelt_WIP_Document.docx](./Rosevelt_WIP_Document.docx) | v1.0    | 22 July 2026 | ✅ Submitted |

**What it contains:**

- Title page, declaration (student + supervisor + dean signature blocks), acknowledgements
- Abstract / Executive Summary (~800 words)
- **Chapter 1 — Introduction:** Background (Rosevelt Security Services context), Problem Statement (5 problems with statistics), Scope, Proposed Solution (3 surfaces + 4 layers), Significance (3 levels), Research Objectives (5), System Objectives (5)
- **Chapter 2 — Literature Review:** TrackTik, QR-Patrol, Digital Guard Tour (full review + shortfalls each), academic literature (Liu et al. 2008, Lundberg & Lee 2017), 9-column comparative features table
- **Chapter 3 — Methodology:** Target population, purposive sampling, semi-structured interviews, field observation, secondary research, Agile-Spiral hybrid (4 sprints per semester)
- **Chapter 4 — System Requirements and Design Specifications:** System overview, architecture, technology stack table, Level 0 DFD, Level 1 DFD (6 sub-processes), scan validation pseudocode, anomaly detection pseudocode, 6 software components, guard patrol round flowchart (15 steps), entity table (12 entities), data dictionary, database storage analysis, UI design (input screens + output screens)
- References (15) and Appendices (Interview Guide + Glossary)

---

### 📁 06 — Testing

> **The System Test Plan** defines the validation strategy for the platform before deployment. It captures the test environment, scope, test cases, and acceptance criteria for the core user journeys and critical operational workflows.

| Document                                                                     | Version | Date         | Status      |
| ---------------------------------------------------------------------------- | ------- | ------------ | ----------- |
| [Rosevelt_System_Test_Plan_v1.0.docx](./Rosevelt_System_Test_Plan_v1.0.docx) | v1.0    | 22 July 2026 | ✅ Prepared |

**What it contains:**

- Test scope, objectives, and assumptions for the full system
- Functional test cases for patrol verification, incident reporting, SOS handling, and dashboard operations
- Validation criteria for key workflows and business-critical features
- Defect reporting expectations and sign-off readiness checks

---

## 🏗️ Technology Stack

```
Frontend          React + TypeScript + Tailwind + Shadcn/ui
Guard PWA         Workbox (offline) + html5-qrcode + Service Worker
Live Map          Leaflet.js + OpenStreetMap tiles
Charts            Recharts
Backend           Supabase (PostgreSQL 15 + PostGIS + Auth + Realtime + Storage)
Edge Functions    Deno (TypeScript) — scan validation, QR generation, cron jobs
ML Service        Python 3.11 + FastAPI + scikit-learn + SHAP + pandas
ML Algorithm      Isolation Forest (unsupervised anomaly detection)
Explainability    SHAP TreeExplainer (waterfall charts per flagged guard)
Payments          Safaricom Daraja API v2 (STK Push + C2B Confirmation)
SMS               Africa's Talking SMS API
Email             Resend API
Deployment        Vercel (frontend) · Supabase Cloud (backend) · Railway (ML)
CI/CD             GitHub Actions
Version Control   Git (this repository)
```

---

## 📅 Project Timeline

```
May 2026     Week 2–4    ██░░░░░░░░░░  Requirements gathering, proposal, system design
June 2026    Week 1–3    ████░░░░░░░░  Database schema, auth, RLS policies, migrations
July 2026    Week 1–4    ██████░░░░░░  QR pipeline, Guard PWA (scan, offline, SOS, incidents)
August 2026  Week 1–4    ████████░░░░  Admin dashboard, Supabase Realtime, incident module
September    Week 1–4    ██████████░░  ML service, feature engineering, Isolation Forest
October      Week 1–4    ████████████  M-Pesa/SMS, security hardening, system testing
November     Week 1–2    ████████████  Thesis documentation and project defense
```

---

## 📌 Documents Still To Come

The following documents will be added to this repository as the project progresses:

| Document                      | Target Date   | Folder            |
| ----------------------------- | ------------- | ----------------- |
| ML Model Evaluation Report    | October 2026  | `06-ml/`          |
| Security Audit Report (OWASP) | November 2026 | `07-security/`    |
| Guard User Manual             | October 2026  | `08-user-guides/` |
| Admin User Manual             | October 2026  | `08-user-guides/` |
| Client Portal Guide           | October 2026  | `08-user-guides/` |
| Technical Deployment Guide    | October 2026  | `09-technical/`   |
| API Reference Document        | October 2026  | `09-technical/`   |
| Supervisor Meeting Log        | Ongoing       | `10-academic/`    |
| Final Thesis / Project Report | November 2026 | `10-academic/`    |

---

## 📖 How to Read These Documents

If you are an **examiner or supervisor**, start with the Proposal (01) for context, then the SRS (02) to understand what the system does, then the SDS (03) for how it is built, then the WIP (04) for current progress. The WIP is the most recent comprehensive snapshot of the project.

If you are a **developer** picking up this codebase, start with the SDS (03) — specifically sections 2 (data structures and schema), 3 (architecture and components), and 3.5 (ML service pseudocode) — then cross-reference the SRS (02) for the specific functional requirements each component must satisfy.

If you are a **future student** using this as a reference, the WIP (04) is the most readable single document. The SDS (03) contains the most detailed technical specification.

---

## 📬 Contact

**Francis Rushion Gachuri**
BSc Data Science, Year 3.2 — KCA University
📧 2500459@students.kcau.ac.ke
🔢 Admission No. 25/00459
👨‍🏫 Supervisor: Dr. Ivy Chela

---

_This repository is maintained as part of a KCA University BSc Data Science capstone project. Documentation is updated progressively as the project advances through its six-month development cycle._

_Last updated: 26 July 2026_
