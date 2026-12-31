# Medtronic LABS: SPICE

**SPICE** is Medtronic LABS’ open-source primary healthcare platform for connected, outcomes-focused care across communities and primary health facilities. It supports the patient journey from screening and early identification through diagnosis, treatment and ongoing follow-up, helping care teams work together around a patient’s changing needs.

SPICE combines patient information with clinical decision support to help health workers identify risk, prioritize patients who need attention and determine the next step in care. It also gives health system leaders visibility into gaps in service delivery and patient outcomes.

SPICE connects community and facility care in both directions. A community health worker’s screening findings, assessments and referrals inform the facility’s clinical review. The diagnosis, prescription and care plan then guide follow-up in the community.

Built for settings with limited connectivity, SPICE supports offline community workflows and uses open standards to support integration with national health information systems. It is recognized as a [Digital Public Good](https://app.digitalpublicgoods.net/a/10764), and Medtronic LABS works with Ministries of Health to adapt implementation to country needs and plan for long-term country ownership.

📖 **Full documentation: [spice.docs.medtroniclabs.org](https://spice.docs.medtroniclabs.org/)**

---

## What SPICE does

- **Registers households and members** in the community, with consent, so care is organised around the family and the village as well as the individual patient.
- **Supports community-level care** for maternal and child health, non-communicable diseases (such as hypertension and diabetes), eye care and other primary care services, using guided assessments and clinical decision support.
- **Supports facility-level care**: medical review, diagnosis confirmation, lab investigations, prescribing and dispensing.
- **Tracks follow-up and referrals** between community and facility, so patients are not lost between levels of care.
- **Works offline.** Work is saved on the device and synchronised when a connection is available.
- **Gives managers and supervisors visibility** through dashboards, reports and analytics.
- **Adapts to each programme.** Workflows, forms, medications, lab tests, languages and the administrative hierarchy are configurable.
- **Interoperates through open standards.** Clinical data is stored in HL7 FHIR format.

## Platform components

| Component | Used by | Purpose |
|---|---|---|
| Mobile app (Android) | Community health workers, facility staff | Registration, screening, assessment, follow-up, medical review, dispensing; works offline |
| Admin web portal | Administrators | Set up the administrative hierarchy, facilities, users, workflows, medications and lab tests |
| Reporting stack (optional) | Programme managers, analysts | Flattens FHIR data into Postgres tables and charts them in Metabase |
| Backend services and FHIR server | The above applications | Business logic, data storage, synchronisation, notifications |

The open-source release is the common platform. Country programmes add their own enhancements, configuration and modules on top of it.

---

## Repositories

Start with **[spice-platform](https://github.com/Medtronic-LABS/spice-platform)**: it builds and runs the whole stack. All SPICE repositories are licensed under Apache 2.0.

| Repository | Description |
|---|---|
| [`spice-platform`](https://github.com/Medtronic-LABS/spice-platform) | Build, deployment, Docker Compose, seed data and docs spanning all services |
| [`spice-mobile`](https://github.com/Medtronic-LABS/spice-mobile) | Android app for community health workers and facility staff |
| [`spice-web`](https://github.com/Medtronic-LABS/spice-web) | Admin web portal |
| [`spice-service`](https://github.com/Medtronic-LABS/spice-service) | Core clinical and admin services |
| [`spice-user-service`](https://github.com/Medtronic-LABS/spice-user-service) | Users, organisations and authentication |
| [`spice-offline-service`](https://github.com/Medtronic-LABS/spice-offline-service) | Offline data synchronisation for the mobile app |
| [`spice-notification-service`](https://github.com/Medtronic-LABS/spice-notification-service) | Email and SMS notifications |
| [`spice-fhir-server`](https://github.com/Medtronic-LABS/spice-fhir-server) | FHIR server, based on HAPI FHIR |
| [`spice-fhir-mapper`](https://github.com/Medtronic-LABS/spice-fhir-mapper) | Maps SPICE data to and from FHIR |
| [`spice-cfr-service`](https://github.com/Medtronic-LABS/spice-cfr-service) | Community facility registry, reporting and DHIS2 integration |
| [`spice-common-service`](https://github.com/Medtronic-LABS/spice-common-service) | Shared library used by the backend services |

Related projects: [`spice-coaching`](https://github.com/Medtronic-LABS/spice-coaching) (micro-coaching SDK), [`spice-coaching-android`](https://github.com/Medtronic-LABS/spice-coaching-android), [`spice-coaching-dashboard-ui`](https://github.com/Medtronic-LABS/spice-coaching-dashboard-ui), [`data-insights-copilot`](https://github.com/Medtronic-LABS/data-insights-copilot) (natural language queries over patient data).

---

## Impact

**SPICE in Bangladesh**, 47 districts, data up to 21 December 2026 (including records migrated from earlier systems):

| Metric | Number |
|---|---|
| Households registered | **2.4M** |
| People registered | **6.6M** |
| NCD patients (enrolled or referred) | **317K** |
| Health encounters | **9.1M** |
| Active health workers | **3,200+** |

**Published clinical outcomes** from SPICE-enabled programmes:

- *Journal of Hypertension*: 15.2 mmHg reduction in systolic blood pressure in the uncontrolled subgroup.
- *Journal of Clinical Hypertension*: 17.6 mmHg reduction in systolic blood pressure in the uncontrolled subgroup.
- A real-world evidence study of 52,000 patients with hypertension over six months across four countries shows a 7.9 mmHg reduction in blood pressure and control rates improving by 17.7%.
- A real-world evidence study of 20,800 patients with diabetes over six months across four countries shows improved fasting and random blood glucose control.

---

## Data Privacy & Security

SPICE complies with major international standards including GDPR and HIPAA, and with regional regulations in the countries of operation.

- All data is encrypted at rest and in transit
- Role-based access control, with access audited at set intervals
- Data used for reporting and analytics is fully de-identified
- Built on security and privacy by design, with regular vulnerability and risk assessments

Report security problems privately, as described in each repository's `SECURITY.md`, not in a public issue.

---

## Get Involved

- 💬 Start a [discussion on GitHub](https://github.com/orgs/Medtronic-LABS/discussions)
- 🛠️ Read the [contributing guide](https://github.com/Medtronic-LABS/spice-platform/blob/main/CONTRIBUTING.md)
- 📬 [Join the mailing list](https://forms.office.com/r/F5qcfJ0UES?origin=lprLink)
- 📧 [community@medtroniclabs.org](mailto:community@medtroniclabs.org)
- 🌐 [medtroniclabs.org](https://www.medtroniclabs.org) · [LinkedIn](https://www.linkedin.com/company/medtronic-labs) · [YouTube](https://www.youtube.com/@MedtronicLABS-01)
