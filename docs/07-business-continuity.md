# Business Continuity

## 1. Retention of the Previous Application

Following the transition to Workhours PRO, the previous Google Apps Script and Google Sheets application was deliberately retained as an alternative operational system.

Rather than retiring the previous application, the project incorporated it into the wider business continuity architecture.

## 2. Alternative Operational Environment

The legacy application retains its own user interface, business logic and spreadsheet-based data storage.

It provides an alternative environment for working time reporting, absence registration and monthly reporting without relying on the primary application's frontend.

## 3. Bidirectional Data Synchronization

Synchronization mechanisms connect the current production application and the legacy system.

### Legacy to Production

New work and absence records submitted through the legacy application can be transferred to the production backend.

Stable source identifiers and duplicate detection support consistent record creation.

### Production to Legacy

New records, administrative corrections and record invalidations are propagated to the legacy system through persistent synchronization jobs.

Selected employee directory changes are also synchronized.

## 4. Deferred Processing and Delivery Confirmation

Synchronization is separated from the primary registration process.

Persistent queues and outbox records retain pending operations when delivery cannot be completed immediately.

Delivery acknowledgements, retry mechanisms and periodic processing support the completion of pending synchronization tasks.

## 5. Record Consistency

Stable identifiers, revision tracking and duplicate detection support consistency between the two systems.

Historical source information is retained where applicable.

Synchronization controls distinguish new operations from previously processed records and help prevent repeated processing.

## 6. Complementary Protection

The alternative application complements the encrypted backup infrastructure.

Backups preserve primary business data and selected deployed components, while the legacy system provides an alternative operational interface with synchronized business records.

These mechanisms address different aspects of business continuity.

## Outcome

The transition to the current architecture preserved the operational value of the previous application.

Instead of becoming obsolete, the legacy system was incorporated into a complementary business continuity strategy.

![Business continuity architecture](../assets/diagrams/business-continuity.svg)

*The primary application, synchronized alternative system and complementary backup mechanisms.*
