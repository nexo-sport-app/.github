# Nexo Sport App

**Nexo Sport App** is an open-source, multi-platform management system designed for small and medium-sized amateur sports associations, especially team-based organizations.

The goal of the project is to replace fragile spreadsheets, scattered chats, paper archives, external hard drives, and repetitive manual workflows with a modern, secure, configurable, and sustainable platform.

Nexo Sport App aims to help sports associations manage their members, documents, medical deadlines, renewals, events, attendance, transactions, inventory, and internal operations from a single reliable system.

---

## Vision

Running an amateur sports association often means handling many responsibilities with limited time, limited budget, and tools that were never designed for the job.

Member data may be stored in spreadsheets. Medical certificates may be forgotten. Payments may be tracked manually. Event attendance may be collected through weekly messages. Documents may be saved on personal devices or damaged hard drives.

Nexo Sport App is built to make this process safer, more resilient, and easier to maintain.

The application is designed around four main principles:

* **Resilience**: important data should not be lost because of damaged devices, scattered files, or manual mistakes.
* **Security and privacy**: sensitive information, especially medical and personal data, must be protected and access-controlled.
* **Configurability**: each association should be able to adapt the platform to its own rules, workflows, fees, documents, reminders, and roles.
* **Sustainability**: repetitive administrative tasks should be simplified or automated, reducing the workload on volunteers and board members.

---

## Target Users

Nexo Sport App is primarily intended for:

* amateur sports associations
* small and medium-sized clubs
* team-based sports organizations
* associations with recurring memberships, medical certificates, events, payments, and internal roles

The project was inspired by a real-world sports association scenario, but it is intentionally designed to avoid being limited to a single sport.

---

## Core Concept

At its core, Nexo Sport App is an administrative management platform for sports associations.

The main users are the association board and the people responsible for managing the organization, such as presidents, secretaries, treasurers, event managers, coaches, and other authorized roles.

Members also have access to the platform, but mainly to:

* view and update their own personal information
* upload required documents
* check their own medical and membership status
* view upcoming events
* respond to attendance polls
* review their own statistics, documents, payments, and requests

---

## Key Features

### Member Management

Nexo Sport App provides a structured member registry for storing and managing relevant information about each athlete or association member.

Member profiles may include:

* personal information
* contact details
* membership status
* emergency contacts
* medical safety information
* document history
* attendance statistics
* payment status
* internal notes
* roles and permissions

The system is designed so that every user is a member first, while specific responsibilities are assigned through roles.

For example, the president of a small association is still a member, but may also have the roles of treasurer, secretary, or event manager.

---

### Roles and Permissions

Nexo Sport App uses role-based access control.

Planned roles include:

* Super Admin
* President
* Secretary
* Treasurer
* Coach / Event Manager
* Member
* Trial Member

Permissions are designed to be separate and composable.

This means that a person can have multiple roles at the same time, and their permissions are combined accordingly. For example, a president may also act as treasurer and secretary in a smaller association.

Access to sensitive data is restricted based on role and responsibility.

---

### Medical Information and Emergency Contacts

The platform supports the management of medical information that may be relevant in emergency situations.

Examples include:

* blood group
* allergies
* asthma or other relevant conditions
* use of contact lenses
* critical notes useful for emergency responders
* one or more emergency contacts

This information is considered highly sensitive.

Only authorized roles can access it, and every access must be tracked through audit logs to record who viewed what and when.

The goal is to protect user privacy while still making critical information available when needed for safety.

---

### Documents and Deadlines

Nexo Sport App is designed to manage documents and related deadlines, including:

* medical certificates
* membership documents
* identity documents
* privacy forms
* liability waivers
* insurance documents
* payment receipts
* annual renewals

The system should provide reminders for approaching deadlines, such as:

* expiring medical certificates
* annual membership renewal
* insurance renewal
* unpaid or overdue payments
* trial period expiration

When a medical certificate expires, the system should notify the relevant users and continue sending reminders when the document is not updated.

---

### Onboarding and Trial Members

New members follow a step-by-step onboarding flow.

The onboarding process collects the required information and documents, then sends the application for approval by the association board or authorized staff.

The platform also supports trial members.

A trial member can participate for a limited period, such as three training sessions, with a reduced insurance/payment package and a smaller set of required information.

This allows associations to manage trial participation in a safer and more structured way before full membership.

---

### Renewals

Annual renewals are handled through a user consent-based flow.

A renewal may trigger multiple related events, such as:

* membership renewal
* insurance renewal
* annual payment creation
* document checks
* reminder scheduling

These actions do not necessarily need to happen at the same time. The goal is to support a flexible renewal process that reflects how associations actually operate.

---

### Events and Attendance

Nexo Sport App supports the creation and management of events such as:

* training sessions
* tournaments
* friendly matches
* social dinners
* meetings
* courses

Events may include:

* title
* date
* location
* meeting time
* cost
* required equipment
* notes
* attendance poll

The initial attendance flow is intentionally simple: members can respond as either **present** or **absent**.

Attendance data can then be used to generate statistics and help the board understand participation levels over time.

---

### WhatsApp Integration

Many associations already rely on WhatsApp for day-to-day communication.

Nexo Sport App aims to integrate with WhatsApp in order to:

* send event attendance polls
* send reminders
* collect member responses
* synchronize attendance updates back into the platform

The exact technical implementation is intentionally left open for now and will be evaluated later.

---

### Statistics and Internal Reports

The platform aims to provide useful statistics for both members and authorized staff.

Examples include:

* attendance percentage
* number of events attended
* absences
* punctuality
* payment regularity
* internal notes
* reports or flags related to behavior and fair play

In the initial use case, this is especially relevant for sports where honesty and self-reporting are important.

---

### Transactions and Payments

Nexo Sport App starts with manual transaction tracking.

The system should allow associations to register:

* income
* expenses
* membership payments
* annual renewal payments
* insurance payments
* overdue payments
* merchandising purchases
* event-related costs

The platform should support payment states, such as:

* created
* pending
* paid
* overdue
* cancelled

For example, when a member requests an extra team shirt, an order can be created, marked as delivered, and then tracked until payment is completed.

Online payments are a declared goal of the project, but not part of the first minimal version.

---

### Merchandising and Inventory

The system includes basic merchandising and inventory management.

This is useful for associations that provide or sell items such as:

* team shirts
* patches
* uniforms
* accessories
* sport-specific equipment

The platform should help track:

* available stock
* member requests
* delivered items
* extra purchases
* payment status
* historical assignments

For example, a member may receive a shirt and patch during the first registration, but later request additional items at an extra cost.

---

### Audit Log and Privacy

Nexo Sport App is designed with auditability in mind.

The system should track relevant actions such as:

* who updated a member profile
* who uploaded or changed a document
* who changed a payment status
* who accessed sensitive medical information
* who modified an event or attendance record

This is especially important for GDPR compliance, accountability, and user privacy.

The platform aims to follow Italian and European privacy requirements, with special care for sensitive personal and medical data.

---

## Technical Overview

Nexo Sport App is planned as a modern cloud-native application.

### Backend

The backend will be developed with:

* **Java**
* **Quarkus**
* **PostgreSQL**
* **Valkey** for caching
* **S3-compatible object storage** for documents and files

### Authentication

Authentication will be delegated to an identity provider such as **Keycloak**.

The system is expected to support:

* dedicated user credentials
* mandatory two-factor authentication
* role-based authorization
* secure access to sensitive data

### Deployment

The platform is designed to be deployed on **Kubernetes**.

The goal is to build a production-oriented system that demonstrates real-world architecture, scalability, observability, and maintainability.

### Frontend

The first interface will be a **web management dashboard**, focused on board members and association administrators.

Native mobile apps for iOS and Android are part of the future roadmap.

---

## Multi-Tenant Design

Nexo Sport App is planned as a multi-tenant platform.

This means that multiple associations should be able to use the same platform while keeping their data isolated.

Each association should be able to configure its own rules, such as:

* membership types
* trial period duration
* required documents
* annual fees
* insurance rules
* reminders
* event types
* roles and permissions
* renewal workflows

A global platform administration panel is not part of the initial scope and may be considered in the future.

---

## Simplified Roadmap

### Phase 1 — MVP

The first version should focus on the core administrative workflow:

* authentication and roles
* basic tenant / association management
* member registry
* onboarding flow
* trial member management
* document upload and expiration tracking
* medical safety information
* emergency contacts
* event management
* basic attendance polls
* manual transactions
* basic merchandising and inventory
* audit log
* web dashboard

### Phase 2 — Product Hardening

The next phase should improve reliability, usability, and operational readiness:

* better reporting
* advanced reminders
* improved privacy and GDPR tooling
* richer configuration per association
* export features
* improved statistics
* notification system

### Phase 3 — Integrations and Mobile

Future development may include:

* WhatsApp integration
* online payments
* native iOS app
* native Android app
* push notifications
* advanced analytics
* global platform administration tools

---

## Project Goals

Nexo Sport App has two main goals.

The first goal is to solve a real problem for amateur sports associations by providing a safer and more sustainable way to manage administrative, organizational, and member-related workflows.

The second goal is to serve as a complex, real-world open-source project that demonstrates backend architecture, cloud-native deployment, security, privacy, multi-tenancy, and product-oriented thinking.

---

## Current Status

Nexo Sport App is currently in the concept and early design phase.

The project is not yet focused on public contributions. The priority is to define the product vision, validate the core workflows, and build a first concrete version before opening the project more broadly to contributors.

---

## License

License information will be defined as the project evolves.

---

## Summary

Nexo Sport App is a modern, secure, and configurable management platform for amateur sports associations.

It is built to help clubs move away from fragile manual processes and toward a more reliable, auditable, and sustainable digital system.

The long-term ambition is to provide a practical open-source solution for sports associations while also showcasing a realistic, production-oriented software architecture.
