# Production Operations

## 1. Source Control and Environment Management

The application was initially developed and maintained within a local development environment.

As the project matured, its source code, backend components, security policies, service configurations and operational workflows were progressively incorporated into a private GitHub repository.

Local development remains part of the development workflow, complemented by GitHub-based source control, automated verification and operational automation.

Dedicated development and production environments support the evaluation of changes before production deployment.

Source code changes do not automatically trigger production deployment.

## 2. Controlled Release Management

Application releases follow an explicit deployment process.

Firebase Hosting and Cloudflare Worker deployments are managed independently, allowing individual application components to be updated.

Release procedures include source verification, version management and comparison against the currently deployed application.

Previous Cloudflare Worker versions remain available to support rollback when required.

## 3. Automated Quality and Integrity Checks

GitHub Actions provides automated verification mechanisms covering:

- JavaScript syntax validation.
- Source fingerprint verification.
- Screening for embedded secrets.
- Regression tests.
- Isolated routing and permission tests.
- Cloudflare Worker build verification without deployment.
- Post-deployment source comparison.

Published frontend assets and deployed Worker source can be compared against their corresponding repository versions using SHA-256 checksums.

## 4. Automated Backup Architecture

The production application uses two independent scheduled backup workflows.

### Firebase Production Backup

The Firebase backup workflow captures:

- Cloud Firestore business data.
- Firebase Authentication user exports.
- Frontend source files.
- Published Firebase Hosting assets.
- Selected application and service configurations.

A backup manifest records file sizes, checksums and data export statistics.

### Cloudflare Worker Backup

A separate workflow captures the deployed production backend Worker, including its active version, source and selected deployment metadata.

These workflows provide component-level backups rather than a complete system image.

## 5. Backup Encryption and Storage

Backup artifacts are compressed and encrypted using age before being transferred to storage.

Encrypted copies are retained in:

- GitHub Artifacts.
- Google Drive.

The retention policy maintains up to 30 daily backups and 12 monthly backups per backup category in Google Drive.

GitHub Artifacts retain encrypted backup copies for 90 days.

Automated retention workflows manage older backup files according to the defined policy.

## 6. Backup Monitoring and Schema Validation

Independent watchdog workflows monitor the success and freshness of Firebase and Cloudflare Worker backups.

Failed or missing backups generate operational alerts through GitHub Issues.

Periodic Firestore schema validation checks for structural changes that may require adjustments to the regular backup process.

Resolved backup alerts can be closed automatically after subsequent successful checks.

## 7. Operational Credential Management

GitHub OIDC provides federated authentication for Google Cloud operations, reducing dependency on long-lived credentials stored in project files. Cloudflare operational credentials are described in [Security Architecture](05-security.md).

Scheduled credential health checks monitor the availability and validity of the Cloudflare deployment credential without modifying production resources.

## 8. Application-Level Operational Tools

The administrative interface provides operational visibility and selected management functions, including:

- Backup status and manual backup initiation.
- Application and backend version information.
- Security and session management.
- Notification delivery tests.
- Audit records.
- Diagnostic and data integrity checks.

These capabilities bring selected operational tasks into the application itself while preserving administrative access restrictions.

## Outcome

The production application is supported by controlled release procedures, automated verification, independent encrypted backups, retention policies and operational monitoring.

These mechanisms support continued maintenance of the application beyond its initial development and deployment.

![Production backup architecture](../assets/diagrams/production-backups.svg)

*Independent Firebase and Cloudflare Worker backup workflows, encrypted storage, retention and monitoring.*
