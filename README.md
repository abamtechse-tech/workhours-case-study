# Workhours — From Google Forms to a Production Time-Tracking System

Workhours PRO is a time-reporting and employee administration application used in daily business operations.

This engineering case study documents how a practical business requirement evolved from a simple spreadsheet-based solution into a maintained production application.

![Workhours PRO desktop interface](assets/screenshots/pro-desktop-time-report.png)

## Project Evolution

The project evolved through several architectural stages:

| Stage | Technology |
|---|---|
| Initial solution | Google Forms and Google Sheets |
| Custom web application | Google Apps Script |
| Production application modernization | Firebase and Cloudflare Workers |
| Production operations | Controlled releases, automated backups and monitoring |
| Business continuity | Synchronized alternative application |

Each stage addressed practical requirements and limitations encountered during development.

## Current Application

The production application provides:

- Working time and overtime reporting.
- Absence registration.
- Monthly employee reports.
- Employee and account administration.
- Role-based access control.
- Integrated notifications.
- Responsive desktop and mobile interfaces.
- Progressive Web Application support.
- Administrative diagnostics and operational tools.

Additional functionality has been developed and tested locally but remains outside the current production scope until required.

## System Architecture

The architecture combines Firebase and Cloudflare services, with centralized backend processing, managed identity services and dedicated data storage responsibilities.

![Workhours PRO system architecture](assets/diagrams/system-architecture.svg)

The application is supported by local development, GitHub-based source management, controlled releases, automated verification and independent encrypted backup workflows.

The previous Google Apps Script application remains part of the business continuity architecture through bidirectional synchronization of supported business records.

## Technology Stack

| Area | Technologies |
|---|---|
| Frontend | HTML, CSS, JavaScript, PWA |
| Hosting | Firebase Hosting |
| Identity and verification | Firebase Authentication, App Check, reCAPTCHA Enterprise |
| Backend | Cloudflare Workers |
| Data storage | Cloud Firestore, Firebase Realtime Database, Cloudflare KV |
| Notifications | Firebase Cloud Messaging, Telegram |
| Source management and automation | GitHub, GitHub Actions |
| Backup protection | age encryption, GitHub Artifacts, Google Drive |
| Alternative operational system | Google Apps Script, Google Sheets |

## Documentation

| Document | Description |
|---|---|
| [01 — Project Evolution](docs/01-project-evolution.md) | Development history and architectural transitions |
| [02 — Current Application](docs/02-current-application.md) | Production functionality and application screenshots |
| [03 — System Architecture](docs/03-system-architecture.md) | Application components and service responsibilities |
| [04 — Business Logic](docs/04-business-logic.md) | Calculations, validation and record processing |
| [05 — Security Architecture](docs/05-security.md) | Authentication, authorization and data protection |
| [06 — Production Operations](docs/06-production-operations.md) | Releases, automated backups and monitoring |
| [07 — Business Continuity](docs/07-business-continuity.md) | Alternative application and data synchronization |
| [08 — Development Approach](docs/08-development-approach.md) | Development methodology and engineering decisions |

## Repository Scope

This repository is a documentation-only engineering case study of a production application.

It includes architectural documentation, development history, diagrams and selected application screenshots.

Application source code, private business data, credentials and internal infrastructure details are not included.

## License

Copyright © 2026 Abamtech.

The original documentation and architectural diagrams are licensed under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

The application, private source code, screenshots, logos and third-party materials are not covered by this license. See [LICENSE](LICENSE) for the scope of the license and the official legal terms.
