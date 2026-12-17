# Research-Backed Cybersecurity Threat Model of a Hospital-Connected CT Scanner

## Overview

This project documents a cybersecurity threat model of a
generic network-connected Computed Tomography (CT) scanner,
developed using OWASP Threat Dragon v2.6.2 and the STRIDE
threat modeling methodology.

The system architecture and threat scenarios are derived
from published research on medical imaging device
cybersecurity, DICOM communication and hospital radiology
infrastructure.

The objective is to identify potential cybersecurity
threats, examine their security and patient safety
implications, and document proposed mitigations.

## Tools and Methodology

- Threat modeling tool: OWASP Threat Dragon v2.6.2
- Methodology: STRIDE
- Architecture representation: Level 1 Data Flow Diagram
- Model format: JSON
- Research-based threat identification
- Qualitative severity assessment

## System Architecture

The modeled system consists of the following elements:

### Processes

- Host Control PC
- Mechanical Subsystem
- Image Reconstruction

### Data Store

- Scan Configuration File

### Actors

- CT Technologist
- Raw Scan Data Source
- Radiology Information System (RIS) / Patient Record Source
- Picture Archiving and Communication System (PACS)

### Trust Boundaries

- TB01: CT Scanner Domain
- TB02: Hospital Radiology Domain

These boundaries represent conceptual trust domains.
They do not establish the actual network segmentation
or physical deployment of a commercial CT scanner.

## Data Flows

| ID | Data Flow | Source | Destination |
|----|-----------|--------|-------------|
| DF01 | Operator Input | CT Technologist | Host Control PC |
| DF02 | Configuration Retrieval | Scan Configuration File | Host Control PC |
| DF03 | Mechanical Control Commands | Host Control PC | Mechanical Subsystem |
| DF04 | Raw Scan Data | Raw Scan Data Source | Image Reconstruction |
| DF05 | Reconstructed Image Results | Image Reconstruction | Host Control PC |
| DF06 | Patient Association Data | RIS / Patient Record Source | Image Reconstruction |
| DF07 | DICOM Image Transmission | Host Control PC | PACS |

## Architectural Assumptions

The architecture was constructed from published research
and is not based on a specific manufacturer's design.

The following modeling decisions were made:

- The Host Control PC represents the central control
  functionality of the CT scanner.
- Mechanical components are grouped into a single
  logical subsystem.
- Image Reconstruction is represented as a separate
  logical process, not necessarily a separate computer.
- The Raw Scan Data Source is represented as an
  abstract data-producing entity.
- The direct connection between RIS and Image
  Reconstruction is an architectural assumption.
- PACS is modeled as the receiving endpoint for
  reconstructed images transmitted using DICOM.

Implementation details that could not be established
from the literature are left unspecified.

## Threat Register

Ten threat records were documented in Threat Dragon.

| ID | Threat | Intended STRIDE Classification |
|----|--------|--------------------------------|
| CT-T01 | Unauthorized modification of scan configuration file | Tampering |
| CT-T02 | Manipulation of mechanical control commands | Tampering |
| CT-T03 | Unauthorized modification of reconstructed CT images | Tampering |
| CT-T04 | Malicious modification of patient-image association | Tampering |
| CT-T05 | Ransomware-induced CT scanner unavailability | Denial of Service |
| CT-T06 | Interception of sensitive DICOM data | Information Disclosure |
| CT-T07 | Unauthorized modification of DICOM images during transmission | Tampering |
| CT-T08 | Unauthorized disclosure of patient data from PACS | Information Disclosure (Deferred) |
| CT-T09 | Unauthorized modification of RIS scheduling data | Tampering (Deferred) |
| CT-T10 | Introduction of malicious content into DICOM files | Tampering |

Each threat record contains a description, research
references, potential consequences, severity,
proposed mitigations and relevant assumptions.

Severity ratings are provisional qualitative
assessments. Numerical risk scores have not been
assigned.

## Deferred Threats

CT-T08 and CT-T09 are retained for future decomposition
of PACS and RIS.

Both systems are represented as external actors in the
current DFD. Threat Dragon does not offer the intended
STRIDE categories for these elements.

Their intended classifications and deferred dispositions
are documented in their threat descriptions. The
structured JSON category for both records remains
Spoofing, and their status remains Open.

## Proposed Security Mitigations

The model documents proposed controls including:

- Authentication, authorization and least privilege
- Configuration integrity verification
- Application allowlisting and malware protection
- Mechanical command validation
- Patient identity and image association validation
- DICOM communication protected using TLS
- Certificate and private key management
- DICOM object integrity and content validation
- Network segmentation
- Security auditing and monitoring
- Backup and recovery

For DF07, TLS and mutual authentication are proposed
to protect DICOM communication between the CT scanner
and PACS.

The proposed controls have not been implemented or
experimentally verified as part of this project.

## Patient Safety Considerations

Potential patient safety consequences were considered
during threat identification, including:

- Unintended scanner operation
- Unintended mechanical movement
- Incorrect or manipulated clinical images
- Incorrect patient-image association
- Delayed diagnosis or treatment
- Disruption of radiology services

These are potential consequences identified through
threat analysis, not observed clinical incidents.

## Model Validation

The Threat Dragon JSON file was checked for:

- Valid JSON syntax
- Unique threat identifiers
- Data flow endpoint and port references
- Threat-frequency metadata consistency
- Preservation of architecture and threat records

The corrected model was successfully saved using
OWASP Threat Dragon v2.6.2.

## Research References

1. Mahler et al.
   *Know Your Enemy: Characteristics of Cyber-Attacks
   on Medical Imaging Devices.*
   RSNA 2017; arXiv preprint, 2018.
   https://arxiv.org/abs/1801.05583

2. Schmidt, R. and Lim, L. J. (2024).
   *Mitigating cybersecurity risks in radiology—is it
   time to unmask vulnerabilities and fortify cyber
   defenses with ethical hacking?*
   https://doi.org/10.1002/ird3.71

3. Karagiannis et al. (2023).
   *Cybersecurity and Medical Imaging: A Simulation-Based
   Approach to DICOM Communication.*
   Section 3.4 — Encryption.
   https://doi.org/10.3390/app131810072

Additional research context and mitigation references
are documented within the individual model elements
and threat records.

## Opening the Model

1. Open OWASP Threat Dragon v2.6.2.
2. Load the provided JSON file as a local threat model.
3. Open the Level 1 STRIDE diagram.
4. Select individual elements to inspect their
   descriptions and associated threat records.

## Scope and Limitations

This is a research-backed, conceptual cybersecurity
threat modeling project intended for educational
and professional portfolio purposes.

No physical CT scanner testing, DICOM simulation,
penetration testing or experimental attack validation
was performed.

This project does not constitute a manufacturer
cybersecurity risk assessment, product security
certification, clinical safety assessment or
regulatory submission.
