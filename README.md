# 🎉 AWS User Group PH — Events RSVP App

A serverless event RSVP platform built to demonstrate a real-world AWS architecture. Users can browse upcoming AWS User Group PH events, view details, and submit their RSVP — all powered by a fully serverless backend on AWS.

> ⚠️ **Frontend stack:** Plain HTML, CSS, and JavaScript — may be migrated to a modern framework in the future.

---

## 🏗️ Architecture Overview

```
                        ┌─────────────┐
                        │  CloudFront │  ← CDN / Public URL
                        └──────┬──────┘
                               │
                        ┌──────▼──────┐
                        │  S3 Bucket  │  ← Hosts static frontend (HTML/CSS/JS)
                        └─────────────┘       + Event banner images

                               │  (API calls via fetch)
                               ▼
                        ┌─────────────┐
                        │ API Gateway │  ← HTTP API, routes requests
                        └──────┬──────┘
                               │
                        ┌──────▼──────┐
                        │   Lambda    │  ← Business logic (Node.js)
                        └──────┬──────┘
                               │
              ┌────────────────┴────────────────┐
              ▼                                 ▼
     ┌────────────────┐               ┌──────────────────┐
     │  Aurora RDS    │               │    DynamoDB       │
     │  (MySQL / SQL) │               │  (NoSQL / Fast)   │
     └────────────────┘               └──────────────────┘
      Events catalog                   RSVP responses
      (event_id, title,                (pk: EVENT#id,
       venue, date, etc.)               sk: RESPONDENT#email,
                                        response, count)

                               │
                        ┌──────▼──────┐
                        │ CloudWatch  │  ← Logs & monitoring for Lambda
                        └─────────────┘
```

---

## ☁️ AWS Services Used

| Service | Purpose |
|---|---|
| **Amazon S3** | Hosts the static frontend files (HTML, CSS, JS) and stores event banner images |
| **Amazon CloudFront** | CDN that serves the S3-hosted frontend over HTTPS with low latency |
| **AWS API Gateway** | Exposes HTTP endpoints (`GET /events`, `POST /rsvp`, etc.) to the frontend |
| **AWS Lambda** | Serverless function that handles all API logic — reads from RDS, writes to DynamoDB |
| **Amazon Aurora RDS** | MySQL-compatible relational database storing the events catalog |
| **Amazon DynamoDB** | NoSQL database storing RSVP responses and per-event Yes/No counts |
| **Amazon CloudWatch** | Captures Lambda logs, errors, and metrics for monitoring |

---

## 🗄️ Database Design

### Aurora RDS — `events` table (SQL)
Stores structured event data that rarely changes.

```sql
CREATE TABLE events (
  event_id    VARCHAR(36)   PRIMARY KEY,
  title       VARCHAR(255)  NOT NULL,
  description TEXT,
  venue       VARCHAR(255),
  banner_url  VARCHAR(500),
  start_at    DATETIME,
  created_at  DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

### DynamoDB — `events-rsvp-responses` table (NoSQL)
Stores RSVP submissions and aggregated response counts using a single-table design.

| pk | sk | Description |
|---|---|---|
| `EVENT#<id>` | `RESPONDENT#<email>` | Individual RSVP record |
| `EVENT#<id>` | `RESPONSE#Yes` | Aggregated Yes count |
| `EVENT#<id>` | `RESPONSE#No` | Aggregated No count |

---

## 🔌 API Endpoints

All endpoints are exposed through API Gateway and handled by a single Lambda function.

| Method | Path | Description |
|---|---|---|
| `GET` | `/events` | List all events (from Aurora RDS) |
| `GET` | `/event/{event_id}` | Get a single event's details |
| `GET` | `/stats/{event_id}` | Get Yes/No RSVP counts (from DynamoDB) |
| `GET` | `/attendees/{event_id}` | List all attendees for an event |
| `POST` | `/rsvp` | Submit an RSVP (writes to DynamoDB) |

---

## 📁 Project Structure

```
rsvp_project/
├── index.html       # Main page — event grid
├── app.js           # App entry point, initialises the page
├── events.js        # API calls + rendering logic (cards, modal, RSVP form)
├── utils.js         # Shared helpers: apiCall(), formatDate(), formatTime()
├── style.css        # All page and component styles
├── index.js         # AWS Lambda handler (backend — deployed to Lambda)
└── README.md
```

---

## 🚀 Deployment

### Backend (Lambda)
1. Zip `index.js` and upload to your Lambda function (or deploy via AWS SAM / CDK).
2. Set the following **environment variables** on the Lambda function:

| Variable | Description |
|---|---|
| `REGION` | AWS region (e.g. `ap-southeast-1`) |
| `DB_HOST` | Aurora RDS endpoint |
| `DB_USER` | Database username |
| `DB_PASS` | Database password |
| `DB_NAME` | Database name |

### Frontend (S3 + CloudFront)
1. Upload `index.html`, `app.js`, `events.js`, `utils.js`, `style.css` to your S3 bucket.
2. Set `API_BASE_URL` in `utils.js` to your API Gateway invoke URL before uploading:
   ```js
   const API_BASE_URL = 'https://xxxxxxxxxx.execute-api.ap-southeast-1.amazonaws.com';
   ```
3. Invalidate the CloudFront cache after each deployment (`/*`).

---

## 🔒 Notes

- DynamoDB uses a **conditional write** (`attribute_not_exists`) to prevent duplicate RSVPs from the same email per event.
- RSVP count updates are done atomically using a **DynamoDB Transaction** (`TransactWriteItems`) — the individual record and the counter are updated together or not at all.
- CORS is handled inside the Lambda function for all responses.
