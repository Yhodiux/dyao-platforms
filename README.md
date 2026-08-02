# DYAO Platforms

> Reusable business platforms for building scalable solutions.

---

## Overview

DYAO Platforms is the technology product line of the DYAO Ecosystem.

Instead of building every solution from scratch, DYAO develops independent, reusable platforms that provide common business capabilities and can be combined to create complete solutions.

Each platform owns a specific business domain, evolves independently, and integrates with other DYAO platforms through well-defined contracts.

---

## DYAO Ecosystem

```text
DYAO Ecosystem

├── Content
├── Platforms
├── Services
└── Solutions
```

The DYAO Ecosystem is organized into four complementary business lines.

* **Content** creates and manages reusable knowledge assets.
* **Platforms** develop reusable technology capabilities.
* **Services** provide professional expertise and implementation.
* **Solutions** combine Content, Platforms, and Services to solve real business needs.

DYAO Platforms represents the reusable technology layer of the ecosystem.

---

## Platform Catalog

| Platform                   | Responsibility                                      | Status       | Repository                      |
| -------------------------- | --------------------------------------------------- | ------------ | ------------------------------- |
| Academic Platform          | Academic management for educational institutions    | 🚧 Designing | `dyao-academic-platform`        |
| Identity & Access Platform | Authentication, authorization and access management | 🚧 Designing | `dyao-identity-access-platform` |
| Person Platform            | Person lifecycle management                         | 🚧 Designing | `dyao-person-platform`          |
| Document Platform          | Document generation and verification                | 🚧 Designing | `dyao-document-platform`        |
| Notification Platform      | Multi-channel communication services                | 🚧 Designing | `dyao-notification-platform`    |
| Finance Platform           | Financial operations and billing                    | 📋 Planned   | —                               |
| Payroll Platform           | Payroll administration                              | 📋 Planned   | —                               |

---

## Design Principles

* Domain-Driven Design
* Platform-First Architecture
* Single Source of Truth
* Cloud Agnostic
* Configuration over Customization
* API-First Integration
* Independent Platform Lifecycle
* Clear Domain Ownership
* Modular Evolution

---

## Repository Structure

This repository contains the architectural governance of DYAO Platforms.

It defines the shared vision, principles, platform catalog, architectural decisions, and cross-platform standards that guide the entire platform ecosystem.

It does not contain the implementation of individual platforms.

Each platform has its own independent repository, allowing it to evolve, version, and be deployed independently while remaining aligned with the shared architectural vision.

---

## Documentation

The complete architectural documentation is available in the `docs` directory.

---

## Roadmap

The initial focus of DYAO Platforms is the design and development of:

- Identity & Access Platform
- Academic Platform
- Document Platform
- Notification Platform

---

## License

The licensing model for DYAO Platforms is currently under evaluation.

Each platform may define its own licensing terms depending on its intended distribution model.

See the `LICENSE` file for the current repository license.
