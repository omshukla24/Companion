# Companion - Multi-Agent Healthcare Platform

**Companion** is a culturally-aware multi-agent healthcare support system designed to bridge the massive gap between the clinical diagnosis and the home recovery environment. It operates natively on the Prompt Opinion platform using an Agent-to-Agent (A2A) architecture.

## Overview

Most healthcare systems focus entirely on diagnosis. Companion focuses on the emotional, logistical, and cultural chaos that happens *after* the appointment ends. By utilizing 5 specialized micro-agents instead of a monolithic chatbot, the platform achieves high reliability, specific medical formatting, and deep cultural localization (such as Indian vegetarian dietary tracking and family-centric caregiving logistics).

## System Architecture

The platform utilizes Prompt Opinion's native Workspace and Patient Scopes to propagate context between 5 distinct agents.

```mermaid
graph TD
    P[Patient / User] -->|1. Input Symptoms| SC[Symptom Companion]
    SC -->|Structured Clinical Brief| P
    P -->|2. Uploads OCR Reports| RD[Report Decoder]
    RD -->|Plain English Translation| DC[Decision Companion]
    DC -->|3. Compares Surgical Options| P
    P -->|4. Post-Surgery Recovery| RC[Recovery Coach]
    RC -->|14-Day Diet & Psyche Plan| P
    RC -.->|Context Handoff| CC[Caregiver Companion]
    CC -->|5. Meal Prep & Pain Logistics| CG[Family Caregiver]
    
    style P fill:#3498db,stroke:#2980b9,color:#fff
    style CG fill:#9b59b6,stroke:#8e44ad,color:#fff
    style SC fill:#2ecc71,stroke:#27ae60,color:#fff
    style RD fill:#2ecc71,stroke:#27ae60,color:#fff
    style DC fill:#2ecc71,stroke:#27ae60,color:#fff
    style RC fill:#2ecc71,stroke:#27ae60,color:#fff
    style CC fill:#2ecc71,stroke:#27ae60,color:#fff
```

## The Agents

### 1. Symptom Companion
Triages unstructured, sensitive symptoms and outputs a structured clinical brief for doctors, recommending the correct medical specialty.

### 2. Report Decoder
Parses raw OCR data from dense medical reports (MRI, labs, pathology). It bypasses frightening jargon to extract key findings, highlighting both good news and mildly concerning results safely.

### 3. Decision Companion
Objectively compares complex treatment options (e.g., Conservative Management vs. Surgical Excision). It breaks down pros, cons, and realistic recovery timelines to aid in patient consent.

### 4. Recovery Coach
Provides a highly localized, culturally specific 14-day recovery plan. It acts as a psychological buffer against internet-induced anxiety and generates region-specific dietary plans calibrated to the exact healing trajectory.

### 5. Caregiver Companion
Supports the family member who is performing the physical care work. It provides logistical meal-prep instructions, pain-management strategies before dressing changes, and self-care reminders.

## Technical Configuration
- **Platform:** Prompt Opinion
- **LLM Engine:** gpt-4o-mini (via GitHub Models)
- **Formatting:** Strict Markdown schemas configured to prevent token-looping and bypass free-tier rate limits.
- **Data Integration:** Raw OCR text injection to bypass native PDF parsing limitations.

## Repository Structure
The core intelligence of Companion resides in its system prompt architecture. The exact prompt schemas used to configure the 5 agents on the Prompt Opinion platform are documented in the `system-prompts` directory of this repository.
