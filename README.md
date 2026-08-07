# WAH4H Version 2: Hospital Information System

> A Systems Analysis and Design project focused on re-engineering the Wireless Access for Health (WAH4H) platform into a scalable, interoperable, and microservices-based Hospital Information System for Level 2 and Level 3 healthcare facilities.

---

## 📖 Project Overview

Wireless Access for Health (WAH4H) Version 2 is a proposed Hospital Information System (HIS) developed in collaboration with the Wireless Access for Health (WAH) Foundation.

The project addresses the architectural limitations of WAH4H Version 1, originally designed for Level 1 healthcare facilities, by redesigning the system into a modern microservices architecture capable of supporting larger hospitals with multiple departments and higher patient volumes.

The proposed solution follows Domain-Driven Design (DDD), implements Clinical Decision Support (CDS) through a Modified Early Warning Score (MEWS) engine, and adopts healthcare interoperability standards such as HL7 FHIR R4 and PHCDI.

---

## 🎯 Project Objectives

This project aims to:

- Re-engineer WAH4H V1 from a modular monolith into a microservices architecture.
- Improve scalability through independently deployable Functional Service Areas (FSAs).
- Achieve service isolation to eliminate single points of failure.
- Implement Clinical Decision Support using the Modified Early Warning Score (MEWS).
- Support interoperability through HL7 FHIR R4 and PHCDI standards.
- Provide a scalable foundation for future integration with national healthcare systems.

---

## 🏥 Target Healthcare Facilities

The proposed system is designed for:

- Level 2 Hospitals
- Level 3 Hospitals
- Local Government Unit (LGU) Hospitals
- District Hospitals
- Healthcare facilities participating in the PhilHealth YAKAP Program

---

## 🏗️ Proposed System Architecture

The proposed architecture adopts a **Microservices Architecture** using **Domain-Driven Design (DDD)**.

The system is divided into multiple Functional Service Areas (FSAs), each operating independently with its own bounded context and database schema.

### Core Domain Services

- Identity Service
- Clinical Care Service

### Supporting Domain Services

- Scheduling Service
- Billing Service
- Orders & Diagnostics Service

### Generic Domain Services

- Interoperability Service
- Notification Service
- Audit Log Service

---

## ✨ Key Features

- Electronic Medical Records (EMR)
- Patient Registration with Master Patient Index (MPI)
- Admission and Bed Management
- Physician Orders
- Clinical Decision Support (MEWS)
- ICD-10 Diagnosis Support
- HL7 FHIR R4 Interoperability
- PHCDI Mapping
- Smart Inter-Hospital Referral Support
- Notification Service
- Audit Logging

---

## 📂 Repository Contents

```
.
├── docs/
│   ├── Midterm Paper
│   ├── Literature Review
│   ├── Requirements Analysis
│   └── References
│
├── diagrams/
│   ├── C4 System Context Diagram
│   ├── C4 Container Diagram
│   ├── C4 Component Diagram
│   ├── Use Case Diagram
│   └── ERD
│
├── wireframes/
│   ├── Doctor Portal
│   ├── Nurse Portal
│   └── Administrator Portal
│
├── test-cases/
│
└── README.md
```

---

## 📑 Project Deliverables

- Midterm Paper
- C4 System Context Diagram
- C4 Container Diagram
- C4 Component Diagram
- Use Case Diagram
- Fully Dressed Use Cases
- Entity Relationship Diagram (ERD)
- Wireframes / Mockups
- Product Backlog
- Test Cases

---

## 🛠 Technologies & Methodologies

### Methodologies

- Systems Analysis and Design
- Agile Project Management
- Domain-Driven Design (DDD)
- Microservices Architecture

### Standards

- HL7 FHIR R4
- Philippine Core Health Data Interoperability (PHCDI)
- ICD-10

### Modeling Tools

- C4 Model
- UML Use Case Diagram
- Entity Relationship Diagram (ERD)

---

## 👥 Project Team

| Member | Role |
|---------|------|
| Member 1 | Systems Analyst |
| Member 2 | Business Analyst |
| Member 3 | System Designer |
| Member 4 | Documentation & QA |



---

## 📋 GitHub Workflow

This repository follows a collaborative Git workflow.

- GitHub Issues are used to track project tasks.
- Each Issue is assigned to a team member.
- Every Issue is completed in its own Git branch.
- Changes are submitted through Pull Requests.
- Pull Requests are reviewed by another team member.
- Approved Pull Requests are merged into the main branch by the repository maintainer.

---

## 🎓 Academic Information

**Course:** Systems Analysis and Design

**Project:** WAH4H Version 2 – Hospital Information System

**Client:** Wireless Access for Health (WAH) Foundation

**Institution:** Asia Pacific College

---

## 📄 License

This repository is intended for academic purposes only as part of the Systems Analysis and Design course requirements at Asia Pacific College.
