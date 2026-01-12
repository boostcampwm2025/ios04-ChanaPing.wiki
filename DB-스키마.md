
<img width="1331" height="651" alt="Meomun" src="https://github.com/user-attachments/assets/955a0f82-8795-434a-8667-0abfd2ee11c1" />


```mermaid

erDiagram
    AUTH_USERS {
      uuid id PK
    }

    USERS {
      uuid id PK
      timestamptz created_at
    }

    PLACES {
      uuid id PK
      text name
      double latitude
      double longitude
      geography location
      timestamptz created_at
    }

    MESSAGES {
      uuid id PK
      uuid author_id FK
      timestamptz created_at
      text content
      uuid place_id FK
      double latitude
      double longitude
      geography location
    }

    SAVED_MESSAGES {
      uuid user_id PK, FK
      uuid message_id PK, FK
      timestamptz created_at
    }

    MESSAGE_REPORTS {
      uuid id PK
      uuid reporter_id FK
      uuid message_id FK
      timestamptz created_at
    }

    POLICIES {
      uuid id PK
      text version
      text content
      timestamptz created_at
    }

    RESTAURANTS {
      int id PK
      text name
      geography location
    }

    %% Relationships
    AUTH_USERS ||--|| USERS : "id = id (profile)"
    AUTH_USERS ||--o{ MESSAGES : "author_id"
    AUTH_USERS ||--o{ SAVED_MESSAGES : "user_id"
    AUTH_USERS ||--o{ MESSAGE_REPORTS : "reporter_id"

    PLACES ||--o{ MESSAGES : "place_id"

    MESSAGES ||--o{ SAVED_MESSAGES : "message_id"
    MESSAGES ||--o{ MESSAGE_REPORTS : "message_id"


```