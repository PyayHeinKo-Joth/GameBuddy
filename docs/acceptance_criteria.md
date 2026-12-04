# GameBuddy – Acceptance Criteria

## 1. Introduction

This document defines the acceptance criteria for the GameBuddy MVP. These criteria are used to verify that the website meets the functional and non-functional requirements.

## 2. User Registration and Login (FR-01)

| ID | Acceptance Criteria |
|---|---|
| AC-01 | Users can register with a valid username, email, and password. |
| AC-02 | The system rejects duplicate email addresses. |
| AC-03 | Users can log in with correct account details. |
| AC-04 | The system displays an error message for incorrect login details. |
| AC-05 | Users can log out successfully. |

## 3. Gaming Profile Management (FR-02)

| ID | Acceptance Criteria |
|---|---|
| AC-06 | Users can create and edit their gaming profiles. |
| AC-07 | Users can select their preferred games and skill levels. |
| AC-08 | Users can set their preferred languages and gaming availability. |
| AC-09 | Users can add their in-game username or gaming ID. |
| AC-10 | Updated profile information is saved and displayed correctly. |

## 4. Search and Filter Teammates (FR-03)

| ID | Acceptance Criteria |
|---|---|
| AC-11 | Users can browse available gaming players. |
| AC-12 | Users can search for teammates by game name. |
| AC-13 | Users can filter players by rank, language, and availability. |
| AC-14 | The system displays players matching the selected filters. |
| AC-15 | Users can view other players' gaming profiles. |
| AC-16 | The system displays a message when no matching players are found. |

## 5. Teammate Request System (FR-04)

| ID | Acceptance Criteria |
|---|---|
| AC-17 | Users can send teammate requests to other players. |
| AC-18 | Received requests appear in the recipient's request list. |
| AC-19 | Users can accept or reject incoming requests. |
| AC-20 | The system updates the request status correctly. |
| AC-21 | The system prevents duplicate teammate requests. |
| AC-22 | Accepted players appear in each other's teammate lists. |

## 6. Gaming Contact and Connection (FR-05)

| ID | Acceptance Criteria |
|---|---|
| AC-23 | Users can view their accepted teammates. |
| AC-24 | Users can view gaming contact details after a request is accepted. |
| AC-25 | Gaming contact details remain hidden from unaccepted users. |
| AC-26 | Users can remove teammates from their connection list. |
| AC-27 | Gaming contact details become hidden again after a connection is removed. |

## 7. Non-Functional Acceptance Criteria

| ID | Requirement | Acceptance Criteria |
|---|---|---|
| AC-28 | Usability | Users can navigate and access the main website features. |
| AC-29 | Performance | Main pages load within three seconds under normal conditions. |
| AC-30 | Security | Passwords are stored as secure hashes, not plain text. |
| AC-31 | Compatibility | The website displays correctly on desktop and mobile browsers. |
| AC-32 | Privacy | Only accepted teammates can access gaming contact details. |
| AC-33 | Reliability | Saved information remains available after logging out and logging in again. |
| AC-34 | Maintainability | Project files are organized and documented for future updates. |

## 8. Definition of Done

A feature is considered complete when:

- All related functional requirements are implemented.
- All related acceptance criteria are passed.
- The feature is tested and reviewed.
- No critical errors remain.
- The feature works correctly on supported devices.
- The project documentation is updated.

## 9. Conclusion

These acceptance criteria help the development team verify that GameBuddy meets user needs and project requirements. All essential MVP features must satisfy their related acceptance criteria before the website is considered ready for release.
