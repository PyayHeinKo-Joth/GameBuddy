# GameBuddy – Database Design

## 1. Introduction

The GameBuddy database is designed to store and manage user accounts, gaming profiles, game information, teammate requests, and connections.

A relational database structure is used to organize information, reduce duplicate data, and maintain data accuracy.

## 2. Database Objectives

- Store user account information securely.
- Manage gaming profiles and preferences.
- Support teammate searching and filtering.
- Manage teammate requests and connections.
- Protect users' gaming contact information.

## 3. Database Tables

### 3.1 Users Table

Stores user account information.

| Field | Data Type | Key | Description |
|---|---|---|---|
| user_id | INT | PK | Unique user ID |
| username | VARCHAR(50) | | User's username |
| email | VARCHAR(100) | UNIQUE | User's email address |
| password_hash | VARCHAR(255) | | Securely hashed password |
| created_at | DATETIME | | Account creation date |

### 3.2 Gaming Profiles Table

Stores users' personal gaming preferences.

| Field | Data Type | Key | Description |
|---|---|---|---|
| profile_id | INT | PK | Unique profile ID |
| user_id | INT | FK, UNIQUE | References Users |
| language | VARCHAR(50) | | Preferred language |
| availability | VARCHAR(100) | | Gaming schedule |
| bio | TEXT | | Short player introduction |

### 3.3 Games Table

Stores available games on the platform.

| Field | Data Type | Key | Description |
|---|---|---|---|
| game_id | INT | PK | Unique game ID |
| game_name | VARCHAR(100) | UNIQUE | Name of the game |
| category | VARCHAR(50) | | Game category |

### 3.4 User Games Table

Stores each user's preferred games, ranks, and gaming contact details.

| Field | Data Type | Key | Description |
|---|---|---|---|
| user_game_id | INT | PK | Unique record ID |
| user_id | INT | FK | References Users |
| game_id | INT | FK | References Games |
| skill_level | VARCHAR(50) | | Player's rank or skill level |
| gaming_id | VARCHAR(100) | | In-game username or gaming ID |

### 3.5 Teammate Requests Table

Stores requests between gaming players.

| Field | Data Type | Key | Description |
|---|---|---|---|
| request_id | INT | PK | Unique request ID |
| sender_id | INT | FK | User who sends the request |
| receiver_id | INT | FK | User who receives the request |
| status | VARCHAR(20) | | Pending, Accepted, or Rejected |
| created_at | DATETIME | | Request creation date |
| updated_at | DATETIME | | Latest request update |

### 3.6 Connections Table

Stores accepted teammate connections.

| Field | Data Type | Key | Description |
|---|---|---|---|
| connection_id | INT | PK | Unique connection ID |
| user_id | INT | FK | First connected user |
| teammate_id | INT | FK | Second connected user |
| request_id | INT | FK, UNIQUE | Related accepted request |
| connected_at | DATETIME | | Connection creation date |

## 4. Database Relationships

| Relationship | Type |
|---|---|
| Users to Gaming Profiles | One-to-One |
| Users to User Games | One-to-Many |
| Games to User Games | One-to-Many |
| Users to Games | Many-to-Many |
| Users to Teammate Requests | One-to-Many |
| Users to Connections | One-to-Many |
| Teammate Requests to Connections | One-to-Zero-or-One |

## 5. Entity Relationship Diagram (ERD)

```mermaid
erDiagram
    USERS ||--o| GAMING_PROFILES : has
    USERS ||--o{ USER_GAMES : selects
    GAMES ||--o{ USER_GAMES : contains
    USERS ||--o{ TEAMMATE_REQUESTS : sends
    USERS ||--o{ TEAMMATE_REQUESTS : receives
    USERS ||--o{ CONNECTIONS : connects
    TEAMMATE_REQUESTS ||--o| CONNECTIONS : creates
```

## 6. Database Validation Rules

- Every user must have a unique email address.
- Every user can have only one gaming profile.
- Users cannot add the same game more than once.
- Users cannot send teammate requests to themselves.
- Duplicate pending requests are not allowed.
- Request status must be Pending, Accepted, or Rejected.
- A connection is created only after a request is accepted.
- Duplicate connections between the same two users are not allowed.
- Removing a connection prevents further access to private gaming contact details.
- Users can send a new request after a previous connection is removed.

## 7. Security and Privacy

- Passwords must be stored as secure hashes.
- Users can only edit their own profiles.
- Only the request receiver can accept or reject a request.
- Gaming IDs are visible only to accepted and currently connected teammates, or the account owner.
- User email addresses are not displayed publicly.
- Database inputs must be validated to prevent invalid data.

## 8. MVP Feature and Database Mapping

| MVP Feature | Related Database Tables |
|---|---|
| User Account and Gaming Profile | Users, Gaming Profiles, User Games |
| Find Gaming Teammates | Gaming Profiles, Games, User Games |
| Teammate Request System | Users, Teammate Requests |
| Gaming Contact and Connection | User Games, Connections |

## 9. Conclusion

The GameBuddy database contains six main tables that support all essential MVP features. The database structure helps manage user information, gaming preferences, teammate requests, and connections efficiently while protecting user privacy.
