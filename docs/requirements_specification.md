# GameBuddy – Requirements Specification

## 1. Introduction

GameBuddy is a web-based platform that helps online gamers find suitable teammates based on their preferred games, skill levels, languages, and gaming availability.

## 2. User Requirements

Users should be able to:

- Create and manage an account.
- Create a personal gaming profile.
- Find suitable gaming teammates.
- Send and receive teammate requests.
- Connect with accepted teammates.
- Share gaming contact information securely.

## 3. Functional Requirements

### FR-01: User Registration and Login

- Users can register using a username, email, and password.
- Users can log in using their email and password.
- Users can log out of their accounts.
- The system prevents duplicate email registrations.

### FR-02: Gaming Profile Management

- Users can create and edit their gaming profiles.
- Users can select their preferred games.
- Users can enter their skill levels or ranks.
- Users can select their preferred languages.
- Users can set their gaming availability.
- Users can add their in-game username or gaming ID.

### FR-03: Search and Filter Teammates

- Users can browse available gaming players.
- Users can search for players by game name.
- Users can filter players by rank, language, and availability.
- Users can view other players' gaming profiles.

### FR-04: Teammate Request System

- Users can send teammate requests.
- Users can accept or reject incoming requests.
- Users can view pending and accepted requests.
- The system prevents duplicate teammate requests.

### FR-05: Gaming Contact and Connection

- Users can view their connected teammates.
- Users can access gaming contact details after a request is accepted.
- Users can remove teammates from their connection list.
- Gaming contact details are hidden from unaccepted users.

## 4. Non-Functional Requirements

| ID | Requirement | Description |
|---|---|---|
| NFR-01 | Usability | The website should be simple and easy to navigate. |
| NFR-02 | Performance | Main pages should load within three seconds under normal conditions. |
| NFR-03 | Security | User passwords must be securely hashed. |
| NFR-04 | Compatibility | The website should support desktop and mobile browsers. |
| NFR-05 | Privacy | Gaming contact details should only be available to accepted teammates. |
| NFR-06 | Reliability | The system should store and retrieve user information correctly. |
| NFR-07 | Maintainability | The system should be organized for future updates and improvements. |

## 5. Website Pages

| Page | Purpose |
|---|---|
| Home Page | Introduce GameBuddy and its main features. |
| Registration Page | Allow new users to create accounts. |
| Login Page | Allow existing users to access their accounts. |
| Dashboard | Display main features and user activities. |
| Gaming Profile Page | Create and update gaming information. |
| Find Teammates Page | Search and filter gaming players. |
| Player Details Page | Display another player's gaming profile. |
| Teammate Requests Page | Manage incoming and outgoing requests. |
| My Teammates Page | View and manage accepted teammates. |

## 6. System Constraints

- The system requires an internet connection.
- Users must register before sending teammate requests.
- The initial version focuses only on MVP features.
- Real-time messaging, voice chat, and AI matching are not included in the MVP.

## 7. Expected Outcome

The system should provide a simple and secure platform where gamers can find suitable teammates, manage teammate requests, and connect with other players based on their gaming preferences.
