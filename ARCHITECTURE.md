# Medi AI+™ — High-level architecture

Public conceptual research architecture maintained by Provenant AI Labs Pte. Ltd., Singapore.

## System overview

```mermaid
flowchart TD
    S["Clinical data sources<br/>Wearables, medical devices, HIS and EHR"] --> I["Medi AI InterLink™<br/>HL7 v2.x / FHIR interoperability"]
    I --> P["Medi AI PrivacyGate™<br/>Hardware-enforced privacy boundary and controlled transfer"]
    P --> C["Medi AI ClinicalCore™<br/>Structured clinical inference"]
    C --> F["Medi AI PhysioCore™<br/>Physiological modelling research"]
    F --> G["Medi AI SafetyCore™<br/>Safety, uncertainty and inference governance"]
    G --> O["Local research outputs<br/>Early warning and monitoring"]
    P --> M["Medi AI SyncMesh™<br/>Resilient distributed synchronisation"]
    M --> R["Authorised remote systems"]
    E["Medi AI EdgeCore™<br/>Hardware-aware optimisation and inference"] -. supports .-> C
    E -. supports .-> F
    H["Edge gateway<br/>GPU / ARM research platforms"] -. hosts .-> E
    classDef input fill:#e6eef7,stroke:#64748b,color:#172554
    classDef privacy fill:#fef3c7,stroke:#b45309,color:#78350f
    classDef compute fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef safety fill:#dcfce7,stroke:#15803d,color:#14532d
    class S,I,H input
    class P privacy
    class C,F,E,M compute
    class G,O,R safety
```

## Technology responsibilities

| Technology identity | Conceptual responsibility |
|---|---|
| Medi AI InterLink™ | Normalisation and interoperability with structured healthcare data. |
| Medi AI PrivacyGate™ | Hardware-based privacy protection, selective filtering and controlled unidirectional transfer where applicable. |
| Medi AI SyncMesh™ | Resilient edge synchronisation, including research into gossip-based communication and store-and-forward. |
| Medi AI ClinicalCore™ | HL7/FHIR-aware structured clinical inference. |
| Medi AI PhysioCore™ | Research into multivariate and temporal physiological modelling. |
| Medi AI EdgeCore™ | Hardware-aware model optimisation, quantisation, distillation and local inference research. |
| Medi AI SafetyCore™ | Signal-quality-aware inference, uncertainty, safety and governance research. |

## Architectural principles

- Local inference and offline resilience where appropriate.
- Privacy by design and controlled information exchange.
- Modular interoperability and hardware-aware deployment.
- Experimental verification of engineering and clinical performance.
- Separation of research outputs from clinically authorised functionality.

The diagram describes logical relationships, not a physical wiring diagram or a bidirectional path through a data diode. Actual trust boundaries, allowed data flows, hardware and clinical acceptance criteria require configuration-specific engineering and validation.

## Intellectual property and status

This is a conceptual public-facing research architecture, not a release of software, weights, schematics, algorithms, patient data or proprietary implementation specifications. The proposed technology identities are subject to clearance; ™ does not signify registered trademark status. No implementation or clinical validation, regulatory approval, commercial availability, ownership transfer or licence is implied. Medi AI+™ and its underlying Provenant-owned proprietary technology assets remain the property of Provenant AI Labs Pte. Ltd. Project-specific integration through defined interfaces does not transfer ownership or grant an implied licence. Third-party materials remain subject to their applicable rights.

See [Technology portfolio](TECHNOLOGY-PORTFOLIO.md) and [README](README.md).

Official website: https://www.provenantai.sg/
