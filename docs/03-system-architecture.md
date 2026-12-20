# System Architecture

## 1. Architectural Overview

Workhours PRO uses a modular, serverless architecture combining Google Firebase and Cloudflare services.

The architecture separates frontend delivery, identity management, application processing, business data storage, real-time services and operational management.

## 2. Frontend Layer

Firebase Hosting delivers the application frontend, consisting of HTML, CSS and JavaScript components.

The frontend handles user interaction, responsive layouts, application navigation, input validation, personalization and communication with the application API.

Firebase Authentication and App Check are integrated into the frontend, while business data operations are handled by the backend.

## 3. Identity and Application Verification

Firebase Authentication provides the application's identity foundation.

Email and password authentication is handled through Firebase Authentication. Personal PIN-based employee access uses backend verification and Firebase custom authentication tokens.

For the application verification and enforcement details, see [Security Architecture](05-security.md).

## 4. Cloudflare Gateway and Backend Architecture

The Cloudflare architecture consists of three Workers:

- **Production Gateway:** Application entry point for the production environment.
- **Development Gateway:** Application entry point for the development environment.
- **Shared Backend:** Central application processing and business logic.

Both gateways communicate with the shared backend through Cloudflare Service Bindings.

The backend is responsible for authentication verification, authorization, business rules, record management, employee administration, notifications and integration with external services.

## 5. Data Architecture

The application uses two Firebase database services with distinct responsibilities.

### Cloud Firestore

Firestore serves as the primary source of business data, including employee records, time entries, historical records, account-related information, roles, permissions and audit records.

Direct client access is denied through Firestore security rules. Business data operations are performed through the backend.

### Firebase Realtime Database

Realtime Database supports user preferences, language requests, notification events, notification devices, notification feeds and selected operational information.

Security rules restrict client access to explicitly permitted user-specific data and operations.

### Cloudflare KV

Cloudflare KV stores versioned translation bundles used by the application gateways.

Translation resources are delivered independently of the primary business database.

## 6. Notification Architecture

Firebase Cloud Messaging delivers push notifications to compatible devices.

Realtime Database supports in-application notification feeds and related notification state, while Telegram provides an additional notification delivery channel.

Notification processing and delivery are coordinated through the application backend.

## 7. Development and Production Environments

Development and production maintain distinct Firebase projects, application frontends and Cloudflare gateways.

Both environments use a shared backend, with environment-specific access controls and configuration.

This approach separates application entry points and development workflows while retaining centralized backend functionality.

## 8. Legacy System Integration

Google Apps Script and Google Sheets remain part of the wider application architecture as an alternative operational system.

Synchronization mechanisms exchange supported business records between the current application and the previous system, preserving historical continuity.

## 9. Operational Architecture

A private GitHub repository maintains application source, configuration, security policies and automation workflows.

GitHub Actions supports controlled releases, source integrity verification, automated backups and operational monitoring.

GitHub OIDC and managed secrets support selected authentication and administrative operations.

Encrypted backup artifacts are retained in GitHub Artifacts and Google Drive.

## Architectural Summary

The architecture combines specialized managed services, assigning each component a defined responsibility while centralizing business logic and authorization within the application backend.

![Logical system architecture of Workhours PRO](../assets/diagrams/system-architecture.svg)

*Application services, data responsibilities, development and production entry points, and operational management.*
