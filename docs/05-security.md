# Security Architecture

## 1. Layered Security Model

Workhours PRO incorporates security controls across the frontend, identity services, application gateways, backend, databases and operational workflows.

Authentication, application verification and authorization serve distinct responsibilities within the architecture.

## 2. Authentication and Session Management

Firebase Authentication provides the identity foundation for both account-based and personal PIN-based access.

Personal PIN verification is performed by the backend using HMAC-SHA256 with a managed secret and employee-specific context.

Successful PIN verification establishes an authenticated Firebase identity and an application-managed employee session.

Session expiration, revocation, login attempt restrictions and account status checks support controlled access.

## 3. Application Verification

Firebase App Check with reCAPTCHA Enterprise provides an additional application verification layer.

App Check enforcement is enabled for Firebase Authentication, while the Cloudflare backend incorporates independent App Check token verification.

Identity token verification and application verification are handled as separate security controls.

## 4. Role-Based Access Control

The application combines role-based permissions with backend authorization checks.

Employee access, record management, employee administration, account management and operational functions are governed by defined permissions.

Delegated management capabilities allow selected responsibilities to be assigned without granting unrestricted administrative access.

Sensitive administration functions remain restricted to administrator identities.

## 5. Cloudflare Security Controls

Separate development and production gateways provide environment-specific request handling.

Browser origin restrictions, CORS policies, request validation and Cloudflare Service Bindings support controlled communication between application components.

The shared backend performs identity verification and authorization before protected business operations.

## 6. Database Protection

Firestore security rules deny direct client access to business records.

The backend performs authorized database operations using its service identity.

Realtime Database security rules deny access by default and selectively permit authenticated users to access their own preferences and notification information.

Permitted client writes are restricted through ownership and data validation rules.

## 7. Frontend Security

Firebase Hosting applies browser security headers, including:

- Content Security Policy.
- X-Content-Type-Options.
- Referrer-Policy.
- Permissions-Policy.

The application combines browser-level controls with frontend validation and backend enforcement.

## 8. Secure System Integration

Communication between the current application and the legacy Google Apps Script system uses cryptographically signed messages.

HMAC verification, timestamp validation, stable record identifiers and revision tracking support authenticated synchronization and protection against unintended repeated processing.

## 9. Credential and Secret Management

Application credentials and operational secrets are managed separately from source code through Cloudflare-managed secrets and GitHub Actions secrets.

Operational authentication is managed through GitHub OIDC for Google Cloud and dedicated credential secrets for Cloudflare deployment and backup workflows.

Backup artifacts are encrypted before being transferred to external storage.

## 10. Audit and Security Administration

The application records business operations, administrative changes and selected security events.

Audit information includes the actor, operation, timestamp and relevant record states.

The administrative interface provides access to security status, login restrictions, session revocation, audit records and data integrity checks.

## Outcome

The security architecture combines managed identity services, application-level verification, backend authorization, restricted database access and controlled operational processes.

![Layered security architecture](../assets/diagrams/security-architecture.svg)

*Conceptual overview of the application's security layers.*
