# Multi-Agent AI Workflow for Motor Insurance Claims

![Architecture](https://img.shields.io/badge/Architecture-Multi--Agent%20AI-blue)
![Orchestration](https://img.shields.io/badge/Orchestration-Stateful%20Graph%20%2F%20LangGraph-purple)
![Vision](https://img.shields.io/badge/Vision-CLIP%20%7C%20YOLO%20%7C%20DINOv2%20%7C%20Gemini-green)
![Extraction](https://img.shields.io/badge/OCR-Azure%20Custom%20Extraction-0078D4)
![Database](https://img.shields.io/badge/State%20%26%20History-MongoDB-47A248)

An end-to-end **multi-agent agentic AI architecture** that modernizes motor insurance claim processing. It replaces rigid, sequential ML pipelines with a dynamic, state-driven workflow capable of parallel execution, self-correction, cross-modal fraud validation, and Human-in-the-Loop (HITL) escalation.

---

## Table of Contents

- [Problem Statement](#problem-statement)
- [Core Design Principle](#core-design-principle)
- [System Architecture](#system-architecture)
- [Tech Stack & Tooling](#tech-stack--tooling)
- [Agent Responsibilities](#agent-responsibilities)
- [Shared Claim State](#shared-claim-state)
- [Human-in-the-Loop (HITL) & Guardrails](#human-in-the-loop-hitl--guardrails)
- [Example Claim Lifecycle](#example-claim-lifecycle)

---

## Problem Statement

Traditional automated claim systems rely on linear pipelines:

```text
Upload -> Forensics -> Routing -> Vision/OCR -> Database Validation -> Chatbot
```

While simple, sequential pipelines fail in real-world insurance operations:
- **No self-correction:** Low-confidence bounding boxes or blurry OCR fields cascade silently into downstream errors.
- **No parallel execution:** Independent branches (vehicle damage photos vs. policy documents) block each other or cannot easily synchronize findings.
- **No cross-modal reasoning:** Repair invoice line items are rarely cross-verified against actual detected visual damage.
- **No structured escalation:** Borderline fraud signals either hard-reject valid customers or slip through unreviewed.

This project solves these gaps by introducing an **Orchestrator-Worker multi-agent architecture** backed by a persistent **Shared Claim State**.

---

## Core Design Principle

### *"Models Are Tools, Agents Decide"*

Rather than wrapping every ML model inside an independent LLM wrapper (which adds latency and cost), specialized vision and extraction models remain **deterministic tools** with strict input/output schemas. **Agents** form the reasoning layer that selects tools, interprets confidence scores, triggers retries, and routes decisions.

---

## System Architecture

> **Tip:** You can also upload the visual architecture diagram to `docs/architecture.png` and embed it here using `![Workflow Diagram](docs/architecture.png)`.

```mermaid
flowchart TD
    A[Claim Intake] --> O[Orchestrator Agent]
    
    O <--> F[Forensics Agent]
    O -- "CLIP Router" --> D[Damage Assessment Agent]
    O -- "CLIP Router" --> X[Document Agent]
    
    D -- "Parallel Branch 1" --> S[(Shared Claim State - MongoDB)]
    X -- "Parallel Branch 2" --> S
    F --> S
    
    S --> V[Validation Agent]
    V <--> O
    V --> S
    
    S --> H{HITL Checkpoint}
    H -- "Adjuster Decision" --> O
    H --> R1[Approved for Review]
    H --> R2[Needs Info]
    H --> R3[Escalated]
    H --> R4[Rejected]
    
    S <--> C[Chatbot Agent]
```

---

## Tech Stack & Tooling

| Component | Role in Architecture | Type |
|---|---|---|
| **Orchestration Layer** | Stateful graph execution, parallel fan-out/fan-in, HITL checkpointing (e.g., LangGraph) | Control Plane |
| **CLIP** | Zero-shot routing between vehicle damage photos and claim documents | Deterministic Tool |
| **Forensics Suite** | Blank-page detection, perceptual hashing (duplicates), AI-generated image detection, EXIF analysis | Deterministic Tools |
| **YOLO** | Vehicle damage localization and bounding-box detection | Deterministic Tool |
| **Gemini Vision** | Fine-grained damaged part identification, severity grading, and natural-language description | Multimodal Tool |
| **DINOv2** | Document classification (RC, Driving Licence, Policy, Claim Form, FIR, Repair Estimate) | Deterministic Tool |
| **Azure Custom Extraction** | Schema-aligned key-value extraction into structured JSON | Deterministic Tool |
| **MongoDB** | Persistent Shared Claim State, perceptual hash index, historical claims lookup, and audit logs | Storage & Memory |

---

## Agent Responsibilities

### 1. Orchestrator Agent (Supervisor)
- Manages the end-to-end claim lifecycle and enforces bounded retry budgets (max 2 retries per agent).
- Invokes the **Forensics Agent** first to gate file quality.
- Uses **CLIP** to separate vehicle photos from documents, then dispatches the **Damage** and **Document** agents **in parallel**.
- Synchronizes results and triggers the **Validation Agent** before determining the final claim status (`APPROVED_FOR_REVIEW`, `NEEDS_INFO`, `ESCALATED`, or `REJECTED`).

### 2. Forensics Agent
- Verifies evidence integrity before costly downstream inference.
- Silently drops blank pages (with audit logging) and checks perceptual hashes both **within the claim** and **across historical MongoDB claims** to flag reused photos.
- Uses EXIF/metadata inspection to resolve borderline AI-generated image scores rather than blindly rejecting.

### 3. Damage Assessment Agent
- Runs **YOLO** on clean vehicle photos to obtain bounding boxes.
- **Self-correction:** Automatically crops and upscales low-confidence regions to re-run detection.
- Passes annotated base64 overlays to **Gemini Vision** to classify the exact part, damage type, and severity, then de-duplicates overlapping damage across multiple photo angles.

<details>
<summary>Sample Damage Agent Output (JSON)</summary>

```json
{
  "damages": [
    {
      "part": "front_bumper",
      "type": "dent",
      "severity": "moderate",
      "bbox": [120, 340, 410, 560],
      "source_image": "img_03.jpg",
      "yolo_confidence": 0.87,
      "gemini_description": "Dent with paint scraping on left side of front bumper"
    }
  ]
}
```
</details>

### 4. Document Agent
- Classifies uploaded PDFs/images using **DINOv2** and routes each file to its corresponding **Azure Custom Extraction** model.
- Validates extracted fields against strict per-document Pydantic schemas.
- **Self-correction:** Applies image enhancement and retries extraction on low-confidence fields, and tracks `missing_documents` for the Orchestrator.

<details>
<summary>Sample Document Agent Output (JSON)</summary>

```json
{
  "documents": [
    {
      "doc_type": "registration_certificate",
      "source_file": "doc_01.pdf",
      "dinov2_confidence": 0.94,
      "fields": {
        "registration_number": "TN09AB1234",
        "chassis_number": "MAT123456789",
        "owner_name": "Arun Kumar",
        "vehicle_make_model": "Hyundai i20"
      },
      "low_confidence_fields": []
    }
  ],
  "missing_documents": ["repair_estimate"]
}
```
</details>

### 5. Validation Agent
- Queries **MongoDB** by policy number, registration number, and chassis number to retrieve prior claim history.
- Performs **cross-modal consistency checks** (e.g., flagging a repair estimate charging for a `rear_bumper` replacement when only `front_bumper` damage was detected in photos).
- Verifies cross-document alignment and computes an explainable `fraud_score`.

<details>
<summary>Sample Validation Agent Output (JSON)</summary>

```json
{
  "validation": {
    "policy_active": true,
    "cross_doc_match": true,
    "historical_claims_found": 1,
    "discrepancies": [
      "Repair estimate includes rear_bumper replacement, but no rear damage was detected in photos."
    ],
    "fraud_score": 0.62,
    "recommendation": "ESCALATED"
  }
}
```
</details>

### 6. Chatbot Agent
- Interfaces with claimants and adjusters using **read-only access** to the Shared Claim State.
- Strictly grounded: never fabricates policy decisions or payout estimates.
- When status is `NEEDS_INFO`, proactively requests specific missing documents or corrupted re-uploads and wakes up the Orchestrator upon receipt.

---

## Shared Claim State

All agents read from and write to disjoint keys in a single MongoDB-backed state document to prevent race conditions during parallel execution and maintain full regulatory traceability.

```json
{
  "claim_id": "CLM-2026-00482",
  "status": "IN_PROGRESS",
  "files": {
    "raw": ["img_01.jpg", "img_02.jpg", "doc_01.pdf"],
    "vehicle_photos": ["img_01.jpg", "img_02.jpg"],
    "documents": ["doc_01.pdf"]
  },
  "forensics": { "verdicts": {}, "flags": [] },
  "damages": [],
  "documents": [],
  "missing_documents": [],
  "validation": {},
  "retries": { "forensics": 0, "damage": 0, "document": 0 },
  "hitl": { "required": false, "reason": null, "adjuster_decision": null },
  "audit_log": [
    {
      "timestamp": "2026-11-30T10:15:00Z",
      "agent": "orchestrator",
      "action": "dispatched_parallel",
      "targets": ["damage_agent", "document_agent"]
    }
  ]
}
```

---

## Human-in-the-Loop (HITL) & Guardrails

Execution pauses and checkpoints state whenever human oversight is required:

| Trigger | Condition | Adjuster Action |
|---|---|---|
| **Forensics Flag** | Borderline AI-generated image score or historical duplicate photo | Confirm authentic or mark as fraud |
| **Low Extraction Confidence** | Critical document field remains below threshold after max retries | Manually verify/override field value |
| **Fraud / Mismatch Alert** | `fraud_score` exceeds threshold or damage-to-invoice discrepancy found | Approve, request field inspection, or reject |

**Production Guardrails:**
- **Bounded Autonomy:** Hard caps on retries per agent (default: `2`) and total graph steps per claim prevent infinite loops and runaway API costs.
- **Strict Tool Contracts:** Every ML tool returns validated JSON via Pydantic schemas.
- **Full Auditability:** Every routing decision, tool score, and human override is appended to `audit_log` with UTC timestamps.

---

## Example Claim Lifecycle

1. **Intake:** Claimant uploads 4 car photos, an RC PDF, and a garage repair estimate.
2. **Forensics Gate:** Forensics Agent drops 1 blank PDF page and verifies the remaining images are unique and authentic.
3. **Parallel Execution:** Orchestrator uses CLIP to route photos to the **Damage Agent** (YOLO + Gemini) and PDFs to the **Document Agent** (DINOv2 + Azure) concurrently.
4. **Self-Correction:** One photo has low YOLO confidence; the Damage Agent crops and upscales the region, raising confidence from `0.54` to `0.87`.
5. **Cross-Modal Validation:** Validation Agent detects that the repair invoice includes a rear bumper not seen in any damage photo, raising `fraud_score` to `0.62`.
6. **HITL Escalation:** Graph checkpoints and routes to a Human Adjuster with the exact discrepancy highlighted. Once the adjuster responds, the Orchestrator resumes and updates the claimant via the **Chatbot Agent**.
