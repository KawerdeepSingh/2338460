# Campus Notification Microservice

**AffordMed Evaluation — Task 2**

---

## Features

- Full CRUD REST API for notifications
- Real-time push via **Server-Sent Events (SSE)**
- **Priority Inbox** — Top 10 notifications using a Min-Heap (O(N log K))
- Winston structured logging throughout — no `console.log()`
- Clean architecture: service → controller → route

---

## Folder Structure

```
task2-notification-system/
├── src/
│   ├── app.js
│   ├── controllers/
│   │   └── notificationController.js
│   ├── middleware/
│   │   ├── errorHandler.js
│   │   ├── requestLogger.js
│   │   └── sseManager.js              # SSE client registry + push
│   ├── routes/
│   │   └── notificationRoutes.js
│   ├── services/
│   │   └── notificationService.js
│   └── utils/
│       ├── logger.js
│       ├── notificationStore.js       # In-memory store (replace with PostgreSQL)
│       └── priorityInbox.js           # Min-Heap + priority scoring
├── tests/
│   └── priorityInbox.test.js
├── Notification_System_Design.md      # Full system design (Stages 1–6)
├── package.json
└── README.md
```

---

## Setup

```bash
npm install
npm run dev    # port 3002
npm test
```

---

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/health` | Health check |
| POST | `/api/v1/notifications` | Create notification |
| GET | `/api/v1/notifications` | List (paginated) |
| GET | `/api/v1/notifications/:id` | Get by ID |
| PATCH | `/api/v1/notifications/:id/read` | Mark as read |
| DELETE | `/api/v1/notifications/:id` | Delete |
| GET | `/api/v1/notifications/priority?studentId=X` | Top 10 priority inbox |
| GET | `/api/v1/notifications/stream?studentId=X` | SSE real-time stream |

---

## Priority Inbox Algorithm

Uses a **fixed-size Min-Heap (K=10)**:

- **Type weight:** Placement (3) > Result (2) > Event (1)
- **Tiebreaker:** recency (newer = higher score)
- **Score formula:** `typePriority × 10^13 + timestampMs`
- **Time:** O(N log K) to build from N items; O(log K) per live insert
- **Space:** O(K) — heap never exceeds 10 entries

See `src/utils/priorityInbox.js` for full implementation.

---

## System Design

See [`Notification_System_Design.md`](./Notification_System_Design.md) for all 6 stages:
- Stage 1: REST API design + SSE vs WebSocket comparison
- Stage 2: PostgreSQL schema, indexes, partitioning
- Stage 3: Query analysis and optimization
- Stage 4: Redis caching, read replicas, pagination
- Stage 5: Kafka-based async messaging with DLQ
- Stage 6: Min-Heap Priority Inbox with complexity analysis
