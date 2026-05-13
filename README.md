# 🏥 Companion - Multi-Agent Healthcare Platform

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![Platform: Prompt Opinion](https://img.shields.io/badge/Platform-Prompt_Opinion-purple.svg)
![Architecture: Multi-Agent](https://img.shields.io/badge/Architecture-A2A_Multi--Agent-green.svg)

**Companion** is a culturally-aware multi-agent healthcare support system designed to bridge the massive gap between clinical diagnosis and the home recovery environment. It operates natively on the Prompt Opinion platform using an Agent-to-Agent (A2A) architecture.

## 📖 Overview

Most healthcare systems focus entirely on diagnosis. Companion focuses on the emotional, logistical, and cultural chaos that happens *after* the appointment ends. By utilizing 5 specialized micro-agents instead of a monolithic chatbot, the platform achieves high reliability, specific medical formatting, and deep cultural localization (such as Indian vegetarian dietary tracking and family-centric caregiving logistics).

---

## 🏗️ System Architecture & Workflow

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

---

## 🤖 The 5-Agent Suite

| Agent Name | Primary Role | Inputs Handled | Key Output |
|:---|:---|:---|:---|
| **Symptom Companion** | Clinical Triage | Vague, unstructured, or sensitive physical symptoms. | Structured clinical brief and specialist routing recommendation. |
| **Report Decoder** | Medical Translation | Raw OCR text from dense MRI, pathology, and lab reports. | Plain-English summary of key findings, highlighting good news vs. concerns. |
| **Decision Companion** | Surgical Comparison | Diagnoses and confusing/conflicting doctor recommendations. | Objective comparison of treatment options (e.g., Laser vs. Open Wound) including pros, cons, and recovery times. |
| **Recovery Coach** | Day-by-Day Healing | Post-op patient anxiety, cultural diet preferences (e.g., UP Indian Vegetarian). | Hyper-localized 14-day recovery plan, specialized diet, and psychological buffering. |
| **Caregiver Companion** | Family Logistics | Caregiver stress, physical dressing change duties. | Logistical meal-prep (e.g., pressure cooker mechanics), pain-management strategies, and caregiver self-care protocols. |

---

## ⚙️ Technical Specifications & Stack

| Technology / Concept | Implementation Details |
|:---|:---|
| **Platform** | Natively hosted and orchestrated on **Prompt Opinion**. |
| **LLM Engine** | **gpt-4o-mini** (via GitHub Models) for blazing-fast inference and high rate-limit stability. |
| **Architecture** | **A2A (Agent-to-Agent)** framework utilizing Prompt Opinion's Patient Scope. |
| **Context Propagation** | **SHARP / FHIR** extensions ensuring memory persists across all 5 agents. |
| **Prompt Engineering** | Strict **Markdown** schemas. (Complex JSON schemas were intentionally deprecated to eliminate token looping and hallucination on free-tier access). |
| **Data Ingestion** | **OCR Pipeline Workaround** implemented to bypass native PDF parsing limitations, allowing for processing of 13+ page diagnostic bundles. |

---

## 📁 Repository Structure

Because Companion was built natively on the Prompt Opinion platform, the core intelligence of the application resides in its system prompt architecture rather than a traditional codebase. 

The exact prompt schemas, behavioral rules, and formatting instructions used to configure the 5 agents are fully documented and open-sourced in this repository.

*   📂 `system-prompts/`
    *   📄 `1_Symptom_Companion.md`
    *   📄 `2_Report_Decoder.md`
    *   📄 `3_Decision_Companion.md`
    *   📄 `4_Recovery_Coach.md`
    *   📄 `5_Caregiver_Companion.md`

---

## 🔒 Safety & Data Privacy Note
During testing and hackathon demonstration, real-world clinical data was utilized. However, all Protected Health Information (PHI) including Patient IDs, Registration Numbers, and explicit dates were rigorously redacted and de-identified prior to input to maintain strict adherence to HIPAA and Hackathon data integrity guidelines.
