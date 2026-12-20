# Current Application

Workhours PRO is a responsive time-reporting and employee administration application designed for daily business operations on desktop and mobile devices.

## 1. Authentication and Access

The application provides two authentication methods:

- Personal PIN-based employee access.
- Email and password authentication.

The available application features depend on the authenticated user's assigned permissions. Account-based access also supports password recovery and administrative account management.

<p align="center">
  <img src="../assets/screenshots/pro-mobile-login.webp" width="320" alt="Mobile sign-in interface">
</p>

*Mobile sign-in interface showing personal code and account-based access.*

## 2. Working Time Reporting

The time-reporting interface allows users to register working hours through a structured workflow covering:

- Work date.
- Start and end times.
- Break duration.
- Calculated working hours.
- Overtime registration.

Working time and overtime calculations are displayed during registration, followed by a submission confirmation containing the recorded information.

![Desktop working time reporting](../assets/screenshots/pro-desktop-time-report.png)

*Desktop working time reporting interface.*

## 3. Absence Reporting

The application supports both single-day and multi-day absence registration.

Available absence categories include sickness, childcare leave, parental leave, vacation, leave of absence and other reasons.

The interface includes date-range selection, absence-day calculations and applicable weekend inclusion options.

<p align="center">
  <img src="../assets/screenshots/pro-mobile-absence.webp" width="320" alt="Mobile absence reporting">
</p>

*Mobile absence reporting with date-range selection and weekend inclusion controls.*

## 4. Monthly Overview

The overview interface provides access to working time, absence and overtime records through year and month selection.

Monthly summaries allow users to review recorded information, while authorized administrators can correct or remove individual entries.

<p align="center">
  <img src="../assets/screenshots/pro-mobile-overview.webp" width="320" alt="Mobile monthly overview">
</p>

*Mobile monthly overview with working hours, absence and overtime summaries.*

## 5. Employee and Account Management

The employee management interface separates employee records from application authentication accounts.

Authorized users can manage employee information, employment status, personal access codes, account creation, email addresses, password resets and role assignments.

Search and status filtering support the management of active and inactive employees.

![Employee management interface](../assets/screenshots/pro-desktop-employees.webp)

*Employee management interface with selected details concealed.*

## 6. Administrative Workspace

The administration interface is organized into seven functional areas:

- **Overview:** Operational status and recent activity.
- **Security:** Account and security management.
- **Audit:** Administrative and system activity records.
- **Delivery:** Notification delivery configuration.
- **Tools:** Diagnostics, data integrity checks, notification tests, version information and backup initiation.
- **Permissions:** Role and permission management.
- **Backup & System:** Backup results and operational information.

Administrative access is governed by assigned permissions rather than relying solely on a single administrator role.

![Administrative workspace overview](../assets/screenshots/pro-desktop-admin.webp)

*Administrative overview with selected operational details concealed.*

## 7. Notifications

The application includes an integrated notification center with notification details, unread indicators and read-state management.

Push notifications are supported on compatible devices, while Telegram provides an additional operational notification channel.

## 8. Mobile Experience and Personalization

The application supports responsive desktop and mobile layouts, dedicated mobile navigation and installation as a Progressive Web Application.

Guided setup assists users with application installation and notification activation.

Users can personalize their experience through language selection, light and dark themes and persistent preferences.

<p align="center">
  <img src="../assets/screenshots/pro-mobile-time-report.webp" width="320" alt="Mobile working time reporting">
</p>

*Responsive mobile time-reporting interface with dedicated bottom navigation.*
