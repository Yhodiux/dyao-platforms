# DYAO Platforms Blueprint

**Status:** Draft
**Version:** 0.1
**Language:** English
**Scope:** DYAO Platforms
**Audience:** Architects, Product Owners and Platform Engineers

## 1. Purpose

DYAO Platforms is the technology product line of the DYAO Ecosystem.

Its purpose is to design and build reusable, independent, composable, and extensible software platforms that provide common business capabilities across multiple solutions and industries.

Each platform addresses a clearly defined category of business problems and can be:

* used independently;
* combined with other DYAO platforms;
* integrated into DYAO-owned solutions;
* implemented for external organizations;
* deployed and evolved through its own repository and lifecycle.

DYAO Platforms does not represent a single application or monolithic software product.

It is a governed family of technology platforms designed to avoid rebuilding common capabilities for every new solution.

Examples include:

* Academic Platform;
* Identity and Access Platform;
* Person Platform;
* Document Platform;
* Notification Platform;
* Finance Platform;
* Payroll Platform.

The catalog may evolve as new reusable business capabilities are identified.

---

## 2. Position Within the DYAO Ecosystem

DYAO Ecosystem is organized into four primary product and business lines.

Each business line has a distinct purpose and responsibility while collaborating as part of a unified ecosystem.

```text
DYAO Ecosystem
├── Content
├── Platforms
├── Services
└── Solutions
```

### Content

Creates, manages, and governs reusable intellectual and educational assets.

Examples include:

* courses;
* modules;
* lessons;
* assessments;
* guides;
* methodologies;
* prompts;
* templates;
* learning resources;
* documentation.

Content owns educational and intellectual assets.

Platforms may reference or deliver content, but they do not own it.

### Platforms

Designs and develops reusable technology products that solve defined categories of business problems.

Each platform has:

* a clear business responsibility;
* explicit domain boundaries;
* defined data ownership;
* its own repository;
* its own lifecycle;
* documented dependencies and integration contracts.

### Services

Provides professional capabilities to DYAO and external organizations.

Examples include:

* AI Engineering;
* Data Engineering;
* Cloud Engineering;
* Software Development;
* Architecture;
* Consulting;
* implementation services.

Services may design, implement, customize, integrate, operate, or support platforms and solutions.

### Solutions

Combines Content, Platforms, and Services to solve a concrete organizational or customer need.

A solution may use one or several platforms.

Examples include:

* DYAO Academy;
* a university implementation;
* a public-school portal;
* a corporate training solution;
* a customer-specific implementation.

Solutions own their configuration, business implementation, branding, operational data, and customer-specific workflows.

They do not own the reusable platform capabilities on which they are built.

---

## 3. Core Distinction

The ecosystem follows this separation:

```text
Content creates reusable knowledge.

Platforms create reusable technology capabilities.

Services provide professional expertise.

Solutions combine them to solve real needs.
```

DYAO Academy is a Solution.

Academic Platform is a reusable Platform consumed by DYAO Academy and potentially by many other educational implementations.

A decision that benefits only DYAO Academy must not be introduced as a general Academic Platform rule unless it is also valid for other educational institutions.

When a requirement is implementation-specific, it belongs to the Solution configuration or extension layer.

---

## 4. Repository Model

DYAO Platforms uses a distributed repository model.

The governing repository is:

```text
dyao-platforms
```

This repository contains:

* vision;
* shared principles;
* platform catalog;
* ownership rules;
* dependency maps;
* architectural decisions;
* cross-platform standards;
* roadmap references;
* links to individual platform repositories.

It does not contain platform implementation code.

Each platform has its own independent repository.

Example:

```text
dyao-platforms
dyao-academic-platform
dyao-person-platform
dyao-identity-access-platform
dyao-document-platform
dyao-notification-platform
```

Local organization may use the following structure:

```text
F:\
├── dyao-platforms\
└── platforms\
    ├── dyao-academic-platform\
    ├── dyao-person-platform\
    ├── dyao-identity-access-platform\
    ├── dyao-document-platform\
    └── dyao-notification-platform\
```

The `platforms` directory is a local organizational folder, not a Git repository.

The `dyao-platforms` repository documents and governs the platform family but does not physically contain the individual platform repositories.

Each repository owns the implementation of a single platform and evolves independently while remaining aligned with the architectural governance defined by `dyao-platforms`.

---

## 5. Visibility Model

Repositories may have different visibility levels according to their purpose and intellectual-property requirements.

Possible models include:

### Public

The complete repository may be publicly available.

Appropriate for:

* architecture documentation;
* portfolio projects;
* reusable frameworks;
* demonstration implementations;
* non-sensitive components.

### Private

The complete repository remains restricted.

Appropriate for:

* customer implementations;
* production configurations;
* proprietary capabilities;
* security-sensitive components;
* operational systems.

### Partially Public

Public documentation or selected components are separated from private implementation details.

Appropriate for:

* portfolio presentation;
* architecture demonstrations;
* API contracts;
* sample implementations;
* products whose production logic remains private.

No public repository may contain:

* real customer data;
* student data;
* personal information;
* production credentials;
* secrets;
* private infrastructure configuration;
* operational backups.

DYAO Academy production data and customer-specific implementation details remain private, even when the underlying platform has public documentation or reusable components.
