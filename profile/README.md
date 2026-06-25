# Medtronic LABS — Building Health Systems for the Future

> *One patient. One record. Coordinated handoffs at every step.*

**Medtronic LABS** is a nonprofit health systems innovator with a mission to expand access to care for patients across the world. Formed in 2012 in partnership with Medtronic, we design and implement **operating intelligence for health systems** — combining strategy, technology, and in-country execution to unlock sustainable impact at scale.

We work with Ministries of Health and health systems to achieve meaningful improvements in population health outcomes through intelligent enhancement of existing digital infrastructure and care delivery models, starting with primary care.

---

## The Problem

5 million people die each year in low- and middle-income countries from poor-quality care — **not from lack of access, but from fragmented systems that fail to coordinate and act.**

The gaps are predictable and preventable:

| Gap | Reality |
|---|---|
| **Process digitization ≠ transformation** | Digitizing workflows without redesigning them produces more data, not better outcomes |
| **Data interoperability ≠ integration** | Data can flow between systems but doesn't coordinate what happens next |
| **Insight ≠ action** | Dashboards improve visibility, but quality improves only when data drives role-specific actions |
| **Technology tools ≠ outcomes** | Apps and AI support care only when combined with service delivery model innovation |

The result: patients fall through the cracks. A woman with diabetes is screened in her community, referred to a facility, prescribed medication — and told to return in 30 days. Six months later, her blood glucose is uncontrolled and complications begin. No one followed up. No one knew she hadn't returned.

---

## Our Solutions

Medtronic LABS offers an integrated portfolio for health system transformation across the full digital maturity journey — from early digital foundations to advanced, AI-enabled ecosystems.

### 🩺 SPICE — State-of-the-Art Integrated Primary Care Platform

**SPICE** is an open-source, certified [Digital Public Good](https://app.digitalpublicgoods.net/a/10764) and [Global Good for Health](https://globalgoodsguidebook.org/?global_goods=spice) deployed in 8 countries. It transforms how patients are identified, managed, and supported across the community-to-facility care continuum.

**Five core capabilities:**

1. **Intelligent Screening & Case Finding** — Guideline-based eligibility, auto-interpretation, smart referral workflows
2. **Care Quality & Decision Support** — Risk stratification, longitudinal trending, dosing support, treatment nudges, care gap alerts
3. **Care Continuity & Follow-Up Automation** — Referral tracking, missed-visit workflows, structured follow-up
4. **Patient Engagement & Behavioral Support** — Personal health profile, vitals trends, device integrations, behavioral nudges
5. **Population Health Intelligence** — Care cascades, risk tracking, facility benchmarking, workforce analytics

**Four platform modules:**

| Module | What it does |
|---|---|
| **SPICE Core** | Offline-first clinical workflows, risk stratification, integrated primary care protocols, clinical decision support |
| **SPICE Engage** | Targeted follow-up, automated SMS, 2-way SMS, in-app calling |
| **SPICE Insights** | MoH report downloads, operational & clinical KPI dashboards, level-based user access |
| **SPICE Connect** | FHIR, HL7, DHIS2, OpenMRS, ICD-11 integrations |

SPICE 2.0 expands clinical coverage to the full primary care spectrum: malaria, ANC, PNC, child health, iCCM, TB, HIV, and immunization — built to WHO and national guidelines, with offline-first CHW workflows.

### 🔗 Care Coordination Engine (CCE)

The **CCE** is a protocol-based open network that intelligently connects existing digital systems for longitudinal care coordination. It doesn't replace systems — it orchestrates them.

> *Observe → Detect → Act*

The CCE reads events from existing EHRs and HIEs, identifies critical breaks (missed follow-ups, lost referrals, protocol drift), and drives time-bound actions to the right stakeholder — automatically.

**What it enables:** closed-loop referrals · care gap monitoring · escalation ladders · point-of-care guidance · performance-based financing integration

See the [openphc](https://github.com/openphc) org for CCE source code.

### 🗺️ Blueprint Execution

For governments ready to transform at a national scale, LABS provides end-to-end advisory and execution: landscape assessment, stakeholder alignment, architecture blueprints, tech stack configuration, pilot, and institutionalization — turning a digital health plan into a functioning national system.

---

## Impact

*Through April 2026*

| Metric | Number |
|---|---|
| Population screened | **1.8M+** |
| Patients enrolled | **414K+** |
| Lives improved | **219K+** |
| Health workers trained | **10K+** |
| Countries active | **8** |

**Clinical outcomes (peer-reviewed):**
- −15.2 mmHg reduction in systolic blood pressure (uncontrolled hypertension cohort) — *Journal of Hypertension*
- −17.6 mmHg reduction in systolic blood pressure — *Journal of Clinical Hypertension*
- 19% improvement in hypertension control rates across 84,700 patients in 6 countries
- Meaningful HbA1c reduction in 32,000+ diabetic patients across 6 countries

**Active programs:** Ghana · Kenya · Sierra Leone · Tanzania · Rwanda · Bangladesh · United States

---

## Repositories

All SPICE source code is open-source under BSD-3-Clause. The platform is modular — teams can deploy individual components or the full stack.

| Repository | Description |
|---|---|
| [`spice-server`](https://github.com/Medtronic-LABS/spice-server) | Core backend services (Java/Spring Boot) |
| [`spice-2.0-server`](https://github.com/Medtronic-LABS/spice-2.0-server) | SPICE 2.0 server — expanded primary care disease coverage |
| [`spice-android`](https://github.com/Medtronic-LABS/spice-android) | Android app for CHWs and clinicians (Kotlin) |
| [`spice-2.0-android`](https://github.com/Medtronic-LABS/spice-2.0-android) | SPICE 2.0 Android — offline-first CHW workflows |
| [`spice-admin-web`](https://github.com/Medtronic-LABS/spice-admin-web) | Admin portal for program management (TypeScript) |
| [`spice-2.0-admin-web`](https://github.com/Medtronic-LABS/spice-2.0-admin-web) | SPICE 2.0 admin web (TypeScript, BSD-3-Clause) |
| [`spice-fhir-adapter`](https://github.com/Medtronic-LABS/spice-fhir-adapter) | Converts SPICE data to FHIR format for HIE interoperability |
| [`spice-coaching`](https://github.com/Medtronic-LABS/spice-coaching) | Micro-coaching SDK — AI-driven coaching for health workers |
| [`spice-coaching-android`](https://github.com/Medtronic-LABS/spice-coaching-android) | Android app for micro-coaching |
| [`spice-coaching-dashboard-ui`](https://github.com/Medtronic-LABS/spice-coaching-dashboard-ui) | Dashboard UI for micro-coaching program management |
| [`data-insights-copilot`](https://github.com/Medtronic-LABS/data-insights-copilot) | Natural language queries over patient data — clinicians ask questions, get statistical summaries and charts (Python) |
| [`openPHC`](https://github.com/Medtronic-LABS/openPHC) | OpenPHC DPI building blocks (see also [openphc org](https://github.com/openphc)) |
| [`hapi-fhir-jpaserver-starter`](https://github.com/Medtronic-LABS/hapi-fhir-jpaserver-starter) | HAPI FHIR JPA server — FHIR R4 persistence layer |

---

## Documentation

Full SPICE platform documentation is at **[spice.docs.medtroniclabs.org](https://spice.docs.medtroniclabs.org/)**, covering architecture, clinical workflows, deployment guides, API references, and interoperability patterns.

More about our technology platform at **[medtroniclabs.org/technology-platform](https://www.medtroniclabs.org/technology-platform/)**.

---

## Data Privacy & Security

SPICE is built with security and privacy by design — compliant with GDPR, HIPAA, and all regional regulations in countries of operation.

- All data encrypted at rest and in transit
- Reporting data de-identified before landing in the secure data warehouse
- Role-based access controls with regular access audits
- Regular assessments against the latest privacy and security standards
- Government-owned by design — no vendor lock-in; your system, your data

---

## Get Involved

SPICE is open infrastructure for governments, health systems, and digital health implementers worldwide.

- 📖 Read the [documentation](https://spice.docs.medtroniclabs.org/)
- 💻 Explore the [repositories](https://github.com/orgs/Medtronic-LABS/repositories)
- 🌐 Learn more at [medtroniclabs.org](https://www.medtroniclabs.org)
- 📧 Reach us at [developer@medtroniclabs.org](mailto:developer@medtroniclabs.org)
- 💼 [LinkedIn](https://www.linkedin.com/company/medtronic-labs) · [YouTube](https://www.youtube.com/@MedtronicLABS-01)
