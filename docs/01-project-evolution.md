## 1. Initial Business Requirement

Before Workhours was introduced, employees recorded their working hours on paper and submitted their timesheets at the end of each month.

This manual process provided limited visibility into working hours throughout the month and lacked systematic tracking and verification. According to feedback from the business, discrepancies in reported working hours occasionally resulted in significant additional costs.

The project originated in early 2026 to address these challenges by establishing a centralized, accessible and structured digital time-reporting process, with automated calculations and improved administrative oversight.

## 2. Google Forms & Google Sheets

### Initial Implementation

Google Forms was selected as the initial data collection interface, allowing employees to submit their working hours digitally without requiring direct access to the underlying spreadsheet.

All submissions were automatically stored in a central Google Sheets worksheet, which served as the foundation for data processing, calculations and reporting.

<p align="center">
  <img src="../assets/screenshots/google-form-01.webp" alt="Google Forms: employee selection, reporting date and absence status" width="46%">
  <img src="../assets/screenshots/google-form-02.webp" alt="Google Forms: working hours and break duration registration" width="46%">
</p>

*Retained Google Forms interface — employee identification, reporting date, absence status, working hours and break duration.*

![Google Sheets: central records and calculated working hours](../assets/screenshots/google-sheets-01.webp)

*Retained Google Sheets interface — central time records and calculated working hours.*

### Data Structure and Employee Reporting

The spreadsheet was organized around a central master worksheet and dedicated individual employee worksheets.

Each employee worksheet dynamically retrieved relevant records from the master worksheet, providing monthly views, calculated working hours, absence statistics and indicators for potentially duplicate registrations.

This structure separated centralized data collection from individual reporting without requiring manual duplication of records.

![Initial spreadsheet architecture](../assets/diagrams/initial-spreadsheet-architecture.svg)

### Business Logic Development

Spreadsheet formulas were progressively developed to support:

- Automatic calculation of net working hours.
- Break duration conversion and deduction.
- Shifts extending across midnight.
- Absence classification and statistics.
- Overtime reporting.
- Monthly filtering and aggregation.
- Identification of potentially duplicate daily entries.

Functions such as `FILTER`, `SORT`, `CHOOSECOLS`, `COUNTIFS` and `REGEXEXTRACT` supported automated calculations and dynamic reporting.

### Challenges and Engineering Decisions

One of the initial calculation challenges was handling shifts that extended across midnight. Standard time subtraction could produce incorrect results when the end time was earlier than the start time.

The calculation logic was refined to recognize overnight shifts and correctly deduct break durations.

Additional improvements addressed different break formats, absence conditions and incomplete records.

### Outcome

The initial implementation replaced paper-based reporting with a centralized digital process, providing improved administrative visibility, automated calculations and individual employee reporting.

It established the business logic and data structure that would later support the development of a dedicated web application.

## 3. Google Apps Script

### Transition to a Dedicated Web Application

As the project evolved, Google Apps Script was introduced to overcome the limitations of Google Forms and provide greater control over the application interface, functionality and business processes.

A dedicated web application was developed using HTML, CSS and JavaScript, while Google Sheets remained the central data storage layer.

The application evolved progressively, with new capabilities and architectural improvements introduced throughout this stage.

![Google Apps Script development environment](../assets/screenshots/apps-script-development.webp)

*Retained Google Apps Script development environment showing the application’s source structure and HTML interface foundation.*

### Application Capabilities

The web application introduced:

- A responsive interface for mobile and desktop devices.
- Mobile home-screen access, allowing the web application to be added as an icon for quick access.
- Employee selection and search.
- Working time and absence registration.
- Immediate working time calculations.
- Monthly employee overviews.
- Submission confirmations.
- Centralized employee reporting.

![Working time registration](../assets/screenshots/apps-script-time-report.webp)

*Retained Apps Script application — working time registration.*

![Absence registration](../assets/screenshots/apps-script-absence.webp)

*Retained Apps Script application — absence registration.*

![Monthly employee overview](../assets/screenshots/apps-script-overview.webp)

*Retained Apps Script application — monthly employee overview.*

### Business Logic Development

Google Apps Script became the application backend, handling communication between the web interface and Google Sheets, data processing and business rules.

Calculations previously performed exclusively through spreadsheet formulas were gradually transferred to application logic, allowing greater flexibility in processing and validating employee records.

![Google Apps Script architecture](../assets/diagrams/apps-script-architecture.svg)

*Logical architecture of the progressively developed Apps Script stage, including the retained Google Forms fallback.*

### Working Time Rules Engine

The application was designed to provide flexibility in working time registration while helping administrators identify potential unintentional errors.

A dedicated rules engine was developed to detect unusual working hours, insufficient breaks and irregular daily or weekly rest periods.

Rather than restricting registrations, the system generated visual warnings directly within the spreadsheet, allowing administrators to review potentially incorrect entries while preserving operational flexibility.

### Event-Driven Automation

Google Apps Script triggers were introduced to automate operations associated with form submissions, spreadsheet changes and scheduled background tasks.

These mechanisms supported:

- Automatic calculations and validation.
- Employee worksheet linking.
- Monthly summary updates.
- Data archiving.
- Scheduled background processing.

### Background Processing

A spreadsheet-based task queue was developed to separate selected post-processing operations from the primary registration workflow.

The queue handled archiving, validation, employee worksheet links and formatting through scheduled execution.

It incorporated task status tracking, bounded processing batches, retry mechanisms, recovery of stalled tasks and automatic cleanup of completed jobs.

### Telegram Integration

Telegram was integrated to provide administrators with immediate notifications when employees submitted working hours.

Notifications included registration details, calculated working hours and monthly accumulated hours.

The system also distinguished between registrations originating from Google Forms and the dedicated web application.

This integration improved operational visibility without requiring continuous monitoring of the spreadsheet.

### Performance Optimization

As the application expanded, repeated spreadsheet operations and increasing processing requirements introduced performance challenges.

Caching mechanisms, batch data operations and background processing were introduced to reduce unnecessary calculations, spreadsheet interactions and synchronous processing.

### Data Archiving and Backup

An automated archiving mechanism was introduced to retain copies of submitted records separately from the primary operational worksheet.

The system was subsequently extended with scheduled spreadsheet backups to Google Drive, providing an additional layer of data protection.

### Business Continuity

The original Google Forms interface was retained as an alternative registration channel.

Both interfaces continued to use the same underlying spreadsheet-based data structure, preserving an established fallback mechanism without requiring a separate data storage system.

The alternative registration channel was not required during normal operation of the web application.

### Outcome

The Google Apps Script stage transformed the original spreadsheet-based reporting solution into a dedicated business application with automated workflows, working time validation, operational notifications and background processing.

It also established architectural principles that would continue to influence later development, including separation of responsibilities, performance optimization and business continuity.

## 4. Migration to Firebase and Cloudflare

### Motivation for Architectural Change

As the application expanded, the move toward a new architecture was motivated by broader functional requirements, greater flexibility and improved performance.

Several technical approaches were explored during development before the new architecture was adopted. The existing Google Apps Script application remained in daily use while the new application was prepared for production.

The production transition was from Google Apps Script and Google Sheets to Firebase and Cloudflare Workers, supporting expanded application functionality, structured data management, access control and operational capabilities.

![Migration approach](../assets/diagrams/transitional-architecture.svg)

*The transition from the existing Apps Script application to Workhours PRO, with the previous system retained as a fallback.*

### Employee Migration & Controlled Cutover

Employees were gradually prepared for the transition through the existing application, with personal access code confirmation and optional email registration integrated into their familiar workflow.

The new application was adopted for daily operations after all employees had completed the transition.

The default entry point of the previous application was then replaced with a migration page directing users to the new application. Aggregate visits to the old entry point were monitored to assess continued use, while the previous application was retained as a fallback.

![Migration landing page](../assets/screenshots/migration-landing.webp)

*Legacy application landing page directing employees to Workhours PRO following the completed migration.*

### Outcome

The migration replaced the original application architecture with a modular solution combining Firebase and Cloudflare, while preserving the previous application as an alternative operational system.

## 5. Firebase Migration

### Transition to a Document-Based Architecture

The migration to Firebase and Cloudflare involved moving primary business data from spreadsheet-based storage to Google Cloud Firestore.

This transition established a document-based data model, reducing dependency on spreadsheet structures and providing greater flexibility for application development.

### Frontend Migration

The existing Google Apps Script frontend served as the foundation for the new application.

The original HTML and CSS were initially preserved, while Apps Script template components were converted into static application assets delivered through Firebase Hosting.

The communication mechanism was redesigned to replace Apps Script-specific calls with a dedicated application API.

### Data Model Evolution

The application adopted a structured document-based data model covering:

- Employee records.
- Working time and absence entries.
- User accounts.
- Roles and permission assignments.
- Historical records.

Spreadsheet row references were replaced with document identifiers, providing a more consistent foundation for managing individual records.

### Historical Data Migration

Dedicated migration scripts were developed to transform existing spreadsheet records into structured Firestore documents.

The migration process included employee identity mapping, date and time normalization, working time validation, preservation of historical source references and duplicate prevention.

Historical records were imported in controlled batches, while synchronization mechanisms were introduced to transfer newly submitted records during the transition.

This approach preserved historical business data while supporting the progressive adoption of the new application.

![Firebase migration architecture](../assets/diagrams/firebase-migration.svg)

*Architectural transition from spreadsheet-based storage to Firestore, including historical data migration and separation of application responsibilities.*

### Authentication and Data Access

Firebase Authentication was introduced to support application identity management.

Direct browser access to Firestore was intentionally disabled. Application data operations were routed through a dedicated backend responsible for processing requests and controlling access to business data.

### Preservation of the Previous System

The migration did not involve abandoning the previous Google Sheets and Google Apps Script infrastructure.

Instead, the previous system was retained as a fallback, supported by synchronization mechanisms developed to maintain its operational relevance.

### Outcome

The Firebase migration established the foundation of Workhours PRO, separating frontend delivery, identity management, backend processing and data storage into distinct architectural responsibilities.

Together with the dedicated Cloudflare backend, this created the foundation for subsequent application development.

## 6. Cloudflare Integration

### Dedicated Application Backend

Cloudflare Workers served as the dedicated application backend in the new Firebase-based architecture.

The application's business logic was reimplemented and extended within Cloudflare Workers, establishing a centralized application API.

### Backend Responsibilities

The Cloudflare backend evolved to support:

- Working time, absence and overtime processing.
- Employee and account management.
- Business rules and data validation.
- Authentication token verification.
- Role-based authorization.
- Record management and reporting.
- Duplicate submission protection.
- Operational notifications.
- Synchronization with the previous system.

### Controlled Data Access

The backend became the controlled access layer between the application frontend and Firestore.

Rather than allowing the browser to interact directly with business data, application requests were processed through the backend, where identity, permissions and business rules could be evaluated centrally.

![Cloudflare backend integration](../assets/diagrams/cloudflare-integration.svg)

*The transition from the Apps Script application to a dedicated Cloudflare backend integrated with Firebase.*

### Architectural Separation

This approach established a clear separation between frontend delivery, identity management, business logic and data storage.

Cloudflare Workers and Firebase operated as complementary components rather than competing application platforms.

### Outcome

The integration established a dedicated serverless backend capable of supporting the continued evolution of Workhours PRO independently of the original spreadsheet-based application.

## 7. Application Evolution

### User Interface Evolution

The application interface evolved continuously throughout the project, from Google Forms to a dedicated Apps Script web application and subsequently to Workhours PRO.

Further development included dedicated mobile and desktop layouts, improved navigation, responsive components, visual consistency and user interaction. The established interface served as the foundation for continued development rather than being replaced entirely.

### Time Reporting and Record Management

The established time-reporting functionality was progressively refined, including working time registration, absence reporting, overtime management, monthly overviews and record management.

Business rules, server-side data validation and safeguards against duplicate submissions were further developed within the new architecture.

### Identity and Employee Management

Authentication and employee management evolved to support personal PIN-based access, email/password authentication, account lifecycle management, role-based permissions and delegated administrative access.

### Security Architecture Evolution

Security controls were developed across multiple application layers, combining identity verification, restricted data access and server-side authorization.

Firebase Authentication was complemented by App Check using reCAPTCHA Enterprise. Firestore security rules were designed to deny direct client access to business data, while Realtime Database rules restricted authenticated users to explicitly permitted data and operations.

Firebase Hosting incorporated security-related HTTP headers, including Content Security Policy. The application backend incorporated identity and permission checks, login attempt restrictions, duplicate submission safeguards and administrative audit records.

Cryptographically signed synchronization requests were introduced to authenticate communication with the previous system.

### Cloudflare Gateway Architecture

The Cloudflare architecture evolved beyond a single application Worker. Dedicated development and production gateways were introduced and connected to a shared backend through Cloudflare Service Bindings.

The gateway and backend layers incorporated request validation, origin restrictions and CORS handling alongside application-level authentication and authorization.

Development and production used distinct Firebase projects and application entry points while retaining a shared backend.

### Progressive Web Application

Home-screen access was already supported during the Google Apps Script stage.

The Firebase-based application extended this experience through a web app manifest, service worker integration, standalone presentation, push notifications and application update handling.

### Notifications and Realtime Services

The existing Telegram integration was retained and complemented by an integrated application notification system.

Firebase Cloud Messaging and Firebase Realtime Database were incorporated to support push notifications, notification feeds and user preferences. Firestore remained the primary source of business data.

### Multilingual Support and Personalization

The application was extended to support multiple languages, including Swedish and English, alongside right-to-left interface support, language preferences and visual themes.

Cloudflare KV was incorporated to deliver versioned translation bundles.

### Performance and Frontend Architecture

The frontend evolved through modularization, separation of application components, caching improvements and refinements to application initialization and update handling.

These changes supported continued development of both the user interface and its underlying application structure.

### Administrative Interface

Administrative functionality evolved into an integrated management interface covering employee accounts, permissions, operational settings, audit information, system diagnostics, data integrity and version information.

### Outcome

Workhours PRO evolved from a time-reporting solution into an integrated business application combining employee workflows, administration, security, multilingual interfaces, real-time services and operational management.

The evolution involved continuous development of both the application and its supporting architecture.

![Workhours PRO desktop interface](../assets/screenshots/pro-desktop-time-report.png)

*The current Workhours PRO interface. See [Current Application](02-current-application.md) for additional desktop and mobile screenshots.*

## 8. Production Maturity

### Operational Adoption

Workhours PRO became an established part of the company's daily operations, supporting employee time reporting and administrative workflows.

As operational dependency on the application increased, development priorities expanded to include maintainability, data protection, controlled deployment and business continuity.

### Controlled Development and Deployment

Dedicated development and production environments supported the evaluation of application changes before production deployment.

Version management, regression testing, deployment verification and rollback procedures became part of the development lifecycle.

Production deployment remained an explicit operation rather than an automatic consequence of source code changes.

### Source Control and Configuration Management

Application source code, backend components, database rules and selected service configurations were incorporated into a private GitHub repository.

Deployment verification included comparing published application assets and Worker source against their corresponding repository versions.

Federated authentication through GitHub OIDC and external secret management reduced dependency on long-lived credentials stored in project files.

### Automated Data Protection

Two independent automated backup workflows were developed using GitHub Actions:

- **Firebase Production Backup:** Firestore data, Firebase Authentication, frontend source, deployed Hosting assets and selected configuration.
- **Cloudflare Worker Backup:** The deployed core backend Worker, including its active version and selected deployment metadata.

Backup artifacts were encrypted using age before being stored in GitHub Artifacts and Google Drive, with defined retention policies.

### Monitoring and Operational Verification

Automated watchdog mechanisms were introduced to detect failed or missing backups.

Periodic schema validation and operational notifications supported the identification of backup and data structure issues.

The application also incorporated administrative diagnostics and audit information to support operational oversight.

### Business Continuity

The previous Google Apps Script and Google Sheets application was deliberately retained as an alternative operational system.

Synchronization mechanisms maintained its relevance through record identifiers, operation tracking and deferred processing.

This alternative system complemented the backup infrastructure rather than replacing it.

![Production maturity and operational architecture](../assets/diagrams/production-maturity.svg)

*The development, release management, data protection and business continuity processes supporting Workhours PRO.*

### Outcome

Workhours PRO evolved into an actively used production application supported by controlled development, version-managed configuration, automated data protection and business continuity mechanisms.

Its production maturity developed progressively alongside the company's operational dependency on the system.
