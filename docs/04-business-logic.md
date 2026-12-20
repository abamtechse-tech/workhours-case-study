# Business Logic

## 1. Working Time Calculation

Working time is calculated from the reported start time, end time and break duration.

The calculation supports predefined break durations of 0, 15, 30, 45 and 60 minutes.

The frontend provides immediate calculation feedback, while the backend independently validates the submitted values and calculates the recorded duration.

Working durations are stored in minutes and converted into decimal hours or hours and minutes for presentation.

## 2. Overtime Management

Overtime is recorded separately from regular working time.

The application distinguishes between:

- Compensatory time.
- Paid overtime.

Each overtime record contains its category, start time, end time and calculated duration.

Monthly reporting presents the two overtime categories separately.

## 3. Absence Processing

Absence registration supports individual dates and date ranges.

The selected period is expanded into individual daily absence records, allowing accurate monthly aggregation and correction of individual dates.

Weekends are excluded by default. Parental leave includes an optional setting to include weekends.

The backend validates the selected period and limits each submission to a maximum of 31 included absence days.

## 4. Employee Identity and Record Ownership

Business records are associated with stable employee identifiers rather than relying solely on employee names.

Employee name snapshots preserve the reporting context associated with individual records.

Employee status, authenticated identity and assigned permissions determine whether a user may submit, view or manage records.

## 5. Duplicate Prevention and Idempotency

The application implements multiple mechanisms to reduce accidental duplicate registrations:

- Submission controls in the user interface.
- Unique submission identifiers.
- Backend idempotency records.
- Short-term detection of identical submissions.

Repeated requests using the same submission identifier and matching data return the previously recorded result instead of creating additional entries.

Identical submissions made with different identifiers are subject to an additional duplicate protection mechanism, with exceptions governed by explicit permissions.

## 6. Record Lifecycle and Administrative Corrections

Each record has a unique identifier, creation and modification timestamps, a status and a revision number.

Authorized users can correct work and absence records, including their dates, durations and classifications.

Standard administrative deletion is implemented through record invalidation rather than immediate physical deletion. Invalidated records are excluded from normal monthly reporting.

Audit records preserve the previous and updated record states together with information about the associated operation.

## 7. Monthly Aggregation

Monthly reporting is generated from stored business records rather than separately maintained manual summaries.

Records are selected by employee and reporting period.

The application calculates and presents:

- Total regular working time.
- Registered absence days.
- Compensatory overtime.
- Paid overtime.

Working time is presented in both decimal hours and hours-and-minutes format.

## 8. Transactional Processing and Synchronization

Related business records, audit events, idempotency information and applicable synchronization jobs are committed together through Firestore atomic writes.

Synchronization jobs maintain stable record identifiers and revision information.

The legacy system is updated through deferred processing, separating synchronization delivery from the primary registration operation.

Notification processing also operates separately from the core record creation workflow.

## Outcome

The business logic evolved from spreadsheet formulas into centrally managed application rules, providing a consistent foundation for time reporting, monthly summaries, administrative corrections and synchronization between systems.
