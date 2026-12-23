# Data model

PostgreSQL schema (11.9 or newer), kept as a single baseline migration. Only key columns are shown.

```mermaid
erDiagram
  categories ||--o{ requests : classifies
  users |o--o{ requests : "responsible for"
  users ||--o{ sessions : opens
  requests ||--o{ request_files : contains
  requests ||--o{ ticket_events : "history"
  requests ||--o{ ticket_attachments : has
  requests |o--o{ mail_outbox : "notified by"
  requests |o--o{ printer_unavailability : "books slot"
  printers ||--o{ printer_unavailability : "agenda"

  categories {
    text code PK
    text name
    boolean active
  }
  users {
    bigint id PK
    text email
    text google_sub
    boolean is_admin
    timestamptz deleted_at
  }
  sessions {
    text token PK
    bigint user_id FK
    timestamptz created_at
  }
  requests {
    bigint id PK
    text category_code FK
    text status
    bigint responsible_id FK
    timestamptz deleted_at
  }
  request_files {
    bigint id PK
    bigint request_id FK
    bigint position
    bigint print_time_secs
    bigint filament_mg
    text status
  }
  ticket_events {
    bigint id PK
    bigint request_id FK
    text actor
    text kind
    text from_status
    text to_status
  }
  ticket_attachments {
    bigint id PK
    bigint request_id FK
    bigint file_position
    text stored_name
  }
  mail_outbox {
    bigint id PK
    bigint request_id FK
    text status
    bigint attempts
    timestamptz claimed_until
  }
  printers {
    bigint id PK
    text name
    bigint size_x_mm
    bigint size_y_mm
    bigint size_z_mm
  }
  printer_unavailability {
    bigint id PK
    bigint printer_id FK
    bigint request_id FK
    bigint file_position
    timestamptz starts_at
    timestamptz ends_at
  }
```

## Design notes

- **Allowed states are enforced in the database** with `CHECK` constraints (tickets: `new`, `in_review`, `accepted`, `rejected`, `scheduled`, `printing`, `finished`; files: `pending`, `scheduled`, `printing`, `printed`, `failed`), so a value outside the set cannot be stored. Transitions between states are handled by the backend.
- **Estimate and actual values are kept apart.** Estimated time and filament come from the slicer; the operator's actual time and material are separate columns, so statistics can use either. Sizes are stored as integer micrometres and filament as integer milligrams, which avoids floating-point values.
- **Logical deletion with privacy.** Deleting a ticket replaces its personal data with placeholders and removes its files, but keeps the row, its events and the file metadata for audit and statistics. Operators are deleted logically too, so tickets keep pointing at the same row.
- **Audit trail that outlives users.** `ticket_events` records who did what, with the actor stored as text so history survives the deletion of an operator.
- **Email outbox.** Emails wait in `mail_outbox` until delivered. The sender claims a row with a lease (`claimed_until`) while it delivers it and tracks `attempts` and `next_attempt_at` for retries, so a crash does not lose a message.
- **Agenda as unavailability periods.** A printer is available unless one of its periods covers the moment. Scheduling a file books a period linked to it, with a unique index guaranteeing at most one linked slot per file.
- **Accent-insensitive search** through a `search_normalize` SQL function, so ticket search ignores case and Spanish accents.
- **Time zones.** Instants are `timestamptz`; the backend sets the session time zone to the laboratory's, so local times are read and written correctly while stored instants stay independent of it.