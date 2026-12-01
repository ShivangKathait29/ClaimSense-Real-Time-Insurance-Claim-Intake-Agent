# ClaimSense: Real-Time Insurance Claim Intake Agent

<div align="center">

[![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115%2B-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Google ADK](https://img.shields.io/badge/Google_ADK-2.0%2B-4285F4?style=for-the-badge&logo=google&logoColor=white)](https://google.github.io/adk-docs/)
[![Gemini Live](https://img.shields.io/badge/Gemini-3.8_Live_%26_Flash-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)](https://deepmind.google/technologies/gemini/)
[![Pydantic](https://img.shields.io/badge/Pydantic-v2-E92063?style=for-the-badge&logo=pydantic&logoColor=white)](https://docs.pydantic.dev/)
[![WebSockets](https://img.shields.io/badge/WebSockets-Full_Duplex-010101?style=for-the-badge&logo=socketdotio&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API)

**Real-time multimodal First Notice of Loss (FNOL) intake platform combining a live voice, camera, and optional avatar interface with a 7-stage hybrid Google ADK agent workflow. Features non-blocking background tool execution, Pydantic-constrained extraction, deterministic policy/fraud/safety routing gates, incident sketch generation, and downloadable adjuster handoff packets.**

</div>

---

## Table of Contents

- [Overview](#overview)
- [System Architecture](#system-architecture)
  - [1. Full-Stack Real-Time Multimodal Flow](#1-full-stack-real-time-multimodal-flow)
  - [2. 7-Stage Hybrid ADK Claim Graph](#2-7-stage-hybrid-adk-claim-graph)
- [Core Capabilities](#core-capabilities)
- [Repository Structure](#repository-structure)
- [Subsystems & Engineering Highlights](#subsystems--engineering-highlights)
  - [1. Real-Time Multimodal Transport & Barge-In Handling](#1-real-time-multimodal-transport--barge-in-handling)
  - [2. Non-Blocking Background Tool Execution](#2-non-blocking-background-tool-execution)
  - [3. Hybrid LLM + Deterministic Policy & Fraud Gates](#3-hybrid-llm--deterministic-policy--fraud-gates)
  - [4. Server-Owned Evidence Registry & Camera Verification](#4-server-owned-evidence-registry--camera-verification)
  - [5. Automated Incident Sketch Generation](#5-automated-incident-sketch-generation)
  - [6. Revision-Keyed Workflow Caching & Concurrency Control](#6-revision-keyed-workflow-caching--concurrency-control)
  - [7. Optional Live Avatar Playback (MSE H.264/AAC)](#7-optional-live-avatar-playback-mse-h264aac)
  - [8. Downloadable Adjuster Handoff Packet (ZIP)](#8-downloadable-adjuster-handoff-packet-zip)
- [Quick Start Guide](#quick-start-guide)
  - [Prerequisites](#prerequisites)
  - [1. Local Setup](#1-local-setup)
  - [2. Optional Live Avatar Setup](#2-optional-live-avatar-setup)
  - [3. Configuration Reference](#3-configuration-reference)
- [Try a Sample Claim](#try-a-sample-claim)
- [API Reference](#api-reference)
- [Automated Testing](#automated-testing)

---

## Overview

**ClaimSense** is an end-to-end multimodal insurance FNOL intake system built to conduct natural, low-latency voice and camera conversations with claimants while a background agent team continuously structures, validates, and triages the claim.

Rather than delegating compliance-critical decisions to an unconstrained LLM, ClaimSense separates **conversational intelligence** from **deterministic business rules**:
1. **Live Multimodal Frontend (`live_demo/`)**: Responsive three-column desktop interface (live call & camera, live field notebook, transcript & checklist) that streams PCM16 audio, JPEG camera frames, and optional synchronized avatar video over WebSockets.
2. **Async FastAPI Transport & Tool Runtime (`live_demo/server.py`, `live_demo/live_tools.py`)**: Bridges the browser WebSocket with Gemini 3.8 Live, manages per-session state and rate limits, runs non-blocking tools in parallel, and compiles downloadable ZIP claim packets.
3. **Hybrid Google ADK Claim Graph (`agent.py`, `policies.py`, `schemas.py`)**: A 7-node `SequentialAgent` pipeline pairing Pydantic-validated LLM extraction/classification (`gemini-3.8-flash`) with deterministic Python rule nodes for field validation, policy checks, SIU fraud signals, and emergency escalation.

---

## System Architecture

### 1. Full-Stack Real-Time Multimodal Flow

```mermaid
graph TD
    Client["Browser Client<br/>Vanilla JS + Web Audio + MSE Avatar"] <-->|"Full-Duplex WebSocket (/ws/live)<br/>PCM16 Audio / JPEG Frames / JSON Events"| Server["FastAPI Async Backend<br/>live_demo/server.py"]
    Client -->|"HTTPS REST (/api/sessions, /packet)"| Server

    subgraph "Real-Time Media & Live Session Layer"
        Server <-->|"Gemini Live API"| LiveModel["Gemini 3.8 Live<br/>Voice, Vision & Optional Avatar"]
        Server --> RateLimit["Per-Channel Rate Limiter<br/>& Session Ownership Guard"]
    end

    subgraph "Non-Blocking Background Tools"
        LiveModel -->|"NON_BLOCKING Tool Calls"| Tools["Background Tool Dispatcher"]
        Tools --> PolicyTool["lookup_policy<br/>policy_directory.py"]
        Tools --> SyncTool["sync_claim_packet<br/>ADK Workflow Runner"]
        Tools --> PhotoTool["pin_evidence_photo<br/>Gemini 3.8 Flash Verifier"]
        Tools --> SketchTool["draw_incident_sketch<br/>Gemini 3.1 Flash Image"]
    end

    subgraph "State & Export Layer"
        SyncTool --> Cache["Revision-Keyed Workflow Cache<br/>& asyncio.Lock"]
        Server --> Store["In-Memory IntakeSession Store<br/>30-min TTL"]
        Server --> ZipExport["Adjuster Packet Builder<br/>Markdown + Manifest + Media ZIP"]
    end
```

### 2. 7-Stage Hybrid ADK Claim Graph

```mermaid
graph TD
    Start(["Claimant Transcript + Server Evidence Registry"]) --> N1["1. NormalizeClaimNarrative (LlmAgent)<br/>Gemini 3.8 Flash -> ClaimNarrative"]
    N1 --> N2["2. ValidateRequiredClaimFields (FunctionNode)<br/>Deterministic Field & Date Validation"]
    N2 --> N3["3. ClassifyClaimTypeAndSeverity (LlmAgent)<br/>Gemini 3.8 Flash -> ClaimClassification"]
    N3 --> N4["4. ApplyCoverageAndEvidenceRules (FunctionNode)<br/>Policy Lookup, Doc Rules & Safety Check"]
    N4 --> N5["5. GenerateDocumentChecklist (FunctionNode)<br/>Claim-Type Document Checklist"]
    N5 --> N6["6. FraudSignalAndSafetyGate (FunctionNode)<br/>SIU Timing, High-Loss & Emergency Escalation"]
    N6 --> N7["7. FinalClaimIntakePacket (FinalPacketNode)<br/>Adjuster Handoff & Markdown Packet"]

    N7 --> Route{"Final Routing Decision"}
    Route --> R1["emergency_escalation"]
    Route --> R2["special_investigation"]
    Route --> R3["policy_review"]
    Route --> R4["needs_docs"]
    Route --> R5["ready_for_adjuster"]
```

---

## Core Capabilities

- **Full-Duplex Live Conversation**: Speak or type in the same live session with real-time input/output transcripts and instant barge-in interruption.
- **Camera Damage Verification**: Stream live camera frames; the agent captures relevant views (`pin_evidence_photo`), independently verifies visibility, and labels unconfirmed frames so the adjuster sees the exact photo.
- **Automated Incident Sketches**: When the camera is off and sufficient scene details are provided, generates hand-drawn style field-notebook illustrations via `gemini-3.1-flash-image` and redraws on claimant corrections.
- **Optional Synchronized Live Avatar**: Streams H.264/AAC avatar video via Media Source Extensions (MSE) with automatic fallback to voice-only mode on unsupported browsers or decoder failures.
- **Live Field Notebook UI**: Continuously updates extracted claim facts, policy verification status, missing blockers, document checklist, and background team activity feed without blocking the call.
- **Deterministic Routing & SIU Gates**: Enforces 5 auditable routing outcomes (`emergency_escalation`, `special_investigation`, `policy_review`, `needs_docs`, `ready_for_adjuster`) backed by explicit rule IDs and an audit trail.
- **Downloadable Adjuster Packet**: Exports a self-contained ZIP archive with Markdown intake notes, structured evidence manifest, captured camera frames, and incident sketches.

---

## Repository Structure

```text
insurance_claim_live_agent_team/
├── agent.py                  # 7-stage Google ADK hybrid SequentialAgent workflow
├── schemas.py                # Pydantic v2 structured data contracts for all stages
├── policies.py               # Deterministic validation, coverage, checklist, SIU & packet rules
├── policy_directory.py       # Mock carrier policy directory & policy-number normalization
├── examples.py               # Sample multi-line claim intake narratives for testing
├── live_demo/
│   ├── server.py             # FastAPI REST & WebSocket server, tool execution, ZIP export
│   ├── live_tools.py         # Gemini Live config, system prompts, NON_BLOCKING tool schemas
│   ├── app.js                # Browser WebSocket client, Web Audio PCM16, camera & notebook UI
│   ├── avatar.js             # MSE H.264/AAC avatar video player, interruption & voice fallback
│   ├── index.html            # Responsive three-column desktop / stacked mobile layout
│   └── styles.css            # Field notebook and intake desk styling
├── tests/
│   ├── test_regressions.py   # Policy rules, evidence registry, SIU gates & workflow regressions
│   ├── test_live_turns.py    # Live turn handling, transcript ordering & tool dispatch tests
│   ├── test_avatar.py        # Avatar configuration, validation & media framing tests
│   ├── client-regressions.cjs# 18 Node.js frontend state, interruption & camera-mode tests
│   └── avatar-player.cjs     # 7 Node.js MSE MP4 box reassembly & playback recovery tests
├── .env.example              # Environment variable template
├── requirements.txt          # Python dependencies
└── README.md                 # Project documentation
```

---

## Subsystems & Engineering Highlights

### 1. Real-Time Multimodal Transport & Barge-In Handling
Located in `live_demo/server.py` and `live_demo/app.js`:
- Runs concurrent `client_to_gemini` and `gemini_to_client` asyncio tasks over `/ws/live` with a 20-minute session guard and clean task cancellation on disconnect.
- Validates incoming payloads strictly: JPEG magic-byte verification (`\xff\xd8\xff`) for camera frames, PCM16 byte-alignment checks for 16 kHz audio, message byte limits, and sliding-window rate limits per channel (`text`, `audio`, `video`, `camera_state`).
- Uses `ActivityHandling.START_OF_ACTIVITY_INTERRUPTS` so speaking or typing mid-response immediately flushes queued audio/video playback and cancels stale output chunks.

### 2. Non-Blocking Background Tool Execution
Located in `live_demo/live_tools.py` and `live_demo/server.py`:
- All four tools (`lookup_policy`, `sync_claim_packet`, `pin_evidence_photo`, `draw_incident_sketch`) are declared with `types.Behavior.NON_BLOCKING` so the voice agent keeps conversing while background tasks run.
- Tool responses use dynamic scheduling (`scheduling_for`): urgent findings (e.g., safety escalations) return `INTERRUPT`, while routine updates return `WHEN_IDLE`.
- Supports `tool_call_cancellation` to cancel in-flight asyncio tasks if the live model supersedes them.

### 3. Hybrid LLM + Deterministic Policy & Fraud Gates
Located in `agent.py`, `schemas.py`, and `policies.py`:
- **LLM Stages (`gemini-3.8-flash`)**: `NormalizeClaimNarrative` extracts structured facts with turn-ID provenance (`fact_sources`, `safety_facts`, `evidence_records`), and `ClassifyClaimTypeAndSeverity` classifies across 6 claim types (`home_water_damage`, `auto_collision`, `theft_property_loss`, `health_medical_reimbursement`, `travel_delay_cancellation`, `other`).
- **Deterministic Rules (`FunctionNode`)**: Enforces required fields, calendar date checks (rejecting unparseable or future dates), policy period/status/name matching (`POLICY-001`), high-loss thresholds (`LOSS-001` at \$25,000+), negation-aware safety parsing (`SAFE-001`), and SIU signals (`TIMING-001` reported before loss, `TIMING-002` >90-day delay, `EVID-001` \$10,000+ loss without evidence).
- **Compliance Guardrail**: The agent never confirms coverage, liability, or payment; every packet includes an explicit intake disclaimer and numbered audit trail.

### 4. Server-Owned Evidence Registry & Camera Verification
Located in `policies.py` (`prepare_claim`) and `live_demo/server.py`:
- **Trust Boundary**: An LLM can mark documents as `missing`, `planned`, or `available`, but can **never** mint `received` status. `prepare_claim` strips any LLM-asserted `received` flags and only marks documents `received` from the server's captured evidence registry.
- **Independent Visual Verification**: Captured camera frames are checked for freshness (`FRAME_MAX_AGE_SECONDS = 12.0`), tagged with confirmation status, and verified independently rather than blindly trusting claimant labels.

### 5. Automated Incident Sketch Generation
Located in `live_demo/live_tools.py` (`sketch_prompt`) and `live_demo/server.py`:
- Camera-state notices (`APP CAMERA STATE: ON/OFF`) are injected separately from claimant turns so mode toggles never pollute transcript facts.
- **Camera OFF**: Automatically triggers `draw_incident_sketch` (`trigger="automatic"`) once an actual incident has enough visual detail.
- **Camera ON**: Prioritizes real photographic captures (`pin_evidence_photo`) and only sketches on `explicit_request` or `correction`.
- Sketches are explicitly labeled as illustrations and never treated as photographic evidence.

### 6. Revision-Keyed Workflow Caching & Concurrency Control
Located in `live_demo/server.py` (`_run_workflow_cached`):
- Each finalized claimant turn increments `session.revision`.
- Workflow execution is serialized per session via `asyncio.Lock` and cached by revision key; if new turns arrive while a graph run is in flight, the loop automatically re-runs against the latest transcript snapshot instead of overwriting state with stale results.

### 7. Optional Live Avatar Playback (MSE H.264/AAC)
Located in `live_demo/avatar.js` and `live_demo/server.py`:
- Uses Vertex AI Application Default Credentials strictly for the avatar stream while keeping `GOOGLE_API_KEY` for claim extraction and sketches.
- Reassembles arbitrarily split fMP4 boxes in order, preserves initialization segments across turns and interruptions, enforces PNG `< 5 MB` and `>= 704 × 1280` validation for custom portraits, and gracefully degrades to voice-only mode if MSE or decoding fails.

### 8. Downloadable Adjuster Handoff Packet (ZIP)
Located in `live_demo/server.py` (`GET /api/sessions/{session_id}/packet`):
- Compiles an in-memory ZIP archive containing the full Markdown intake packet, JSON evidence manifest, captured JPEG evidence frames, and generated incident sketches.
- Sessions are scoped by HTTP-only ownership cookies (`intake_owner`), bounded to 32 concurrent sessions, and automatically swept after 30 minutes of inactivity.

---

## Quick Start Guide

### Prerequisites
- **Python 3.12**
- **Google API Key** with access to the configured Gemini models
- **Node.js 18+** (for running frontend/avatar regression tests)
- *(Optional)* **Google Cloud SDK (`gcloud`)** with Gemini Live Avatar access for live avatar mode

### 1. Local Setup

```bash
# Create and activate virtual environment
python3.12 -m venv .venv
source .venv/bin/activate   # Windows PowerShell: .venv\Scripts\Activate.ps1

# Install Python dependencies
pip install -r requirements.txt

# Configure environment variables
cp .env.example .env        # Windows PowerShell: Copy-Item .env.example .env
```

Set your API key in `.env`:

```dotenv
GOOGLE_GENAI_USE_VERTEXAI=False
GOOGLE_API_KEY=your-google-api-key
```

Start the FastAPI server:

```bash
python -m uvicorn live_demo.server:app --reload --host 127.0.0.1 --port 4177
```

Open **http://127.0.0.1:4177/** in your browser:
- **Talk**: Start the live voice conversation.
- **Show camera**: Stream damage or documents for live visual capture and verification.
- **Text box**: Send a typed claimant turn through the same live session.
- **Adjuster packet**: Preview and download the complete ZIP claim packet.
- **New intake**: Reset the session and cancel active media/background tasks.

> Intake sessions are stored in memory (30-minute TTL). Download your packet before restarting or resetting; the app does not submit claims to an insurer.

### 2. Optional Live Avatar Setup

Authenticate with Google Cloud Application Default Credentials:

```bash
gcloud auth application-default login
```

Add the avatar settings to `.env` and restart the server:

```dotenv
FNOL_AVATAR_NAME=Kira
FNOL_AVATAR_PROJECT=your-project-id
FNOL_AVATAR_LOCATION=us-central1
FNOL_AVATAR_VOICE=Kore
```

- Keep `GOOGLE_API_KEY` and `GOOGLE_GENAI_USE_VERTEXAI=False` for claim processing and sketches.
- Leave both `FNOL_AVATAR_NAME` and `FNOL_AVATAR_IMAGE` unset for voice-only mode.
- For a custom portrait (allowlisted projects only), set `FNOL_AVATAR_IMAGE` to a PNG under 5 MB and at least `704 × 1280` px (overrides `FNOL_AVATAR_NAME`).
- Avatar video is separate from the claimant's camera and never counts as evidence.

### 3. Configuration Reference

Restart the server after updating `.env`.

| Variable | Default | Purpose |
| :--- | :--- | :--- |
| `GOOGLE_API_KEY` | Required | Google AI Studio key for Gemini Live, extraction, and sketches |
| `GOOGLE_GENAI_USE_VERTEXAI` | `False` | Keep `False` for local AI Studio workflow execution |
| `FNOL_GEMINI_LIVE_MODEL` | `gemini-3.8-live` | Live voice, vision, and optional avatar model |
| `FNOL_SKETCH_MODEL` | `gemini-3.1-flash-image` | Incident sketch generation model |
| `FNOL_VOICE` | `Kore` | Prebuilt voice for voice-only responses |
| `FNOL_TRANSCRIPTION_VOCABULARY` | Empty | Optional comma-separated speech-recognition hints |
| `FNOL_AVATAR_NAME` | Empty | Prebuilt avatar name (empty disables avatar unless image is set) |
| `FNOL_AVATAR_PROJECT` | Empty | Google Cloud project for live avatar transport |
| `FNOL_AVATAR_LOCATION` | `us-central1` | Vertex AI region for avatar API |
| `FNOL_AVATAR_VOICE` | `Kore` | Prebuilt voice for avatar responses |
| `FNOL_AVATAR_IMAGE` | Empty | Custom portrait PNG path (`< 5 MB`, `>= 704 × 1280`) |
| `FNOL_CORS_ORIGINS` | `http://127.0.0.1:4177,http://localhost:4177` | Comma-separated allowed CORS origins |

---

## Try a Sample Claim

Try this fictional scenario with the camera off:

> I'm Maya Singh, policy H0-44721. Our basement flooded when the sump pump failed.
>
> Nobody is hurt. Water entered by the stairs and spread across the carpet toward the boxes.

The agent looks up the mock policy in the background, updates the field notebook, asks for missing blocking fields, and draws an incident sketch once it has enough scene detail.

### Mock Policy Directory

| Policy Number | Policyholder | Policy Line | Status |
| :--- | :--- | :--- | :--- |
| `H0-44721` | Maya Singh | Homeowners (HO-3) | Active |
| `AUTO-90210` | Jordan Lee | Personal Auto | Active |
| `RNT-3008` | Priya Shah | Renters (HO-4) | Active |
| `TRV-7711` | Alex Chen | Single Trip Travel | Active |
| `MED-5520` | Sam Rivera | Supplemental Medical | Active |
| `AUTO-11111` | Chris Park | Personal Auto | Lapsed |

Unknown, lapsed, mismatched-name, and out-of-period policies automatically trigger `POLICY-001` and route to `policy_review`.

---

## API Reference

| Method / Protocol | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/health` | Health check reporting active models, tools, API key status, and avatar config |
| `POST` | `/api/sessions` | Creates a new in-memory intake session and sets ownership cookie |
| `GET` | `/api/sessions/{session_id}` | Returns current claim notebook state, checklist, transcript, and events |
| `DELETE` | `/api/sessions/{session_id}` | Terminates active media/background tasks and deletes the intake session |
| `GET` | `/api/sessions/{session_id}/packet` | Streams downloadable ZIP archive (Markdown packet, manifest, photos, sketches) |
| `WS` | `/ws/live` | Full-duplex WebSocket streaming audio, camera frames, text turns, tool activity, and avatar video |
| `GET` | `/` | Serves the ClaimSense web interface (`live_demo/index.html`) |

---

## Automated Testing

Run all Python and Node.js test suites from the repository root:

```bash
# Python backend, ADK rule gates, live turns & avatar tests
python -m unittest discover -s tests -p "test_*.py"

# Node.js frontend regression tests (18 tests)
node tests/client-regressions.cjs

# Node.js MSE avatar player tests (7 tests)
node tests/avatar-player.cjs
```

Tests cover deterministic claim rules, evidence trust boundaries, session isolation, transcript merging, barge-in interruption, MSE fMP4 box reassembly, voice fallback, and ZIP packet downloads with mocked model calls and media devices.

---

<div align="center">
  <sub>ClaimSense: Real-Time Insurance Claim Intake Agent</sub>
</div>
