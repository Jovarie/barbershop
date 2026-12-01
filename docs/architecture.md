# Architecture and data design

Diagrams for Crown Barbers. GitHub draws them automatically from the text below.

## System architecture

```mermaid
flowchart TB
    user["Customer or barber<br/>(web browser)"]
    firebase["Firebase Authentication<br/>Google sign-in"]

    subgraph gcp["Google Cloud, europe-west2 (London)"]
        direction LR
        app["Flask app<br/>App Engine, gunicorn"]
        email["booking-email<br/>Cloud Run function"]
        reminders["send-reminders<br/>Cloud Run function"]
        scheduler["Cloud Scheduler<br/>18:00 daily"]
        scheduler --> reminders
        reminders -- "each reminder" --> email
        app -- "booked / cancelled" --> email
    end

    subgraph data["Databases"]
        direction LR
        neon[("Neon Postgres<br/>users, services,<br/>hours, bookings")]
        mongo[("MongoDB Atlas<br/>reviews,<br/>activity log")]
    end

    brevo["Brevo email API"]

    user -- "HTTPS pages and /api/v1" --> app
    user -- "sign-in popup" --> firebase
    app -- "verify token" --> firebase
    app -- "SQL" --> neon
    app -- "documents" --> mongo
    reminders -- "tomorrow's bookings" --> neon
    email -- "REST API" --> brevo
```

| Layer | Cloud model | Service |
| --- | --- | --- |
| Web app | PaaS | Google App Engine |
| Background work | Serverless (FaaS) | Cloud Run functions, Cloud Scheduler |
| Databases | DBaaS / SaaS | Neon Postgres, MongoDB Atlas |
| Login, email, CI | SaaS | Firebase Authentication, Brevo, GitHub Actions |

All of these are public cloud services. The app is a **modular monolith** (one Flask app split into blueprints), with event-driven and scheduled work moved out into serverless functions.

## SQL database (Neon Postgres)

```mermaid
erDiagram
    users ||--o| barbers : "is (admin only)"
    users ||--o{ appointments : "books"
    barbers ||--o{ appointments : "takes"
    services ||--o{ appointments : "is booked as"
    barbers ||--o{ working_hours : "works"
    barbers }o--o{ services : "barber_services"

    users {
        int id PK
        string email UK
        string name
        string google_id UK
        string role "customer or admin"
        datetime created_at
    }
    barbers {
        int id PK
        int user_id FK, UK
        text bio
    }
    services {
        int id PK
        string name
        int duration_min
        int price_pence
        bool active
    }
    working_hours {
        int id PK
        int barber_id FK
        int weekday "0 = Monday"
        time start_time
        time end_time
    }
    appointments {
        int id PK
        int customer_id FK
        int barber_id FK
        int service_id FK
        datetime starts_at
        datetime ends_at
        string status "booked or cancelled"
    }
```

Rules the database itself enforces:

- **No double booking:** a unique index on (barber_id, starts_at) where status = 'booked'. Two customers clicking the same slot at once can't both succeed, and a cancelled slot can be booked again.
- **Sensible times:** a check that ends_at is after starts_at.
- **One set of hours per day:** unique (barber_id, weekday) on working_hours.
- Prices are stored in pence (whole numbers) so there are no rounding errors.

## NoSQL database (MongoDB Atlas)

**reviews** (unique index on appointment_id, so one review per booking):

```json
{
  "appointment_id": 42,
  "customer_id": 7,
  "first_name": "Sam",
  "service": "Skin fade",
  "rating": 5,
  "comment": "Best fade I've had in years.",
  "created_at": "2026-11-25T14:03:00Z"
}
```

**activity_log** (TTL index on `at`, so entries delete themselves after 90 days):

```json
{
  "event": "booking_cancelled",
  "at": "2026-11-26T10:15:00Z",
  "user_id": 1,
  "user_name": "Shop Barber",
  "details": {"appointment_id": 42, "by_admin": true}
}
```

The average rating on the home page comes from an aggregation pipeline:
`[{"$group": {"_id": null, "average": {"$avg": "$rating"}, "count": {"$sum": 1}}}]`

## Why each piece of data lives where it does

| Data | Store | Reason |
| --- | --- | --- |
| Users, services, hours, bookings | SQL | Linked by foreign keys; bookings need transactions and the no-double-booking rule |
| Reviews | NoSQL | Read as whole documents; shape may grow (photos, barber replies) without a schema change |
| Activity log | NoSQL | High-volume, append-only, varying details per event; TTL index clears old entries automatically |
