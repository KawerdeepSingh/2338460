# Notification_System_Design.md

**AffordMed Evaluation — Task 2: Campus Notification Microservice**

---

## Stage 1 — REST API Design + Real-Time Mechanism

### REST APIs

---

#### 1. Create Notification

| Field | Value |
|-------|-------|
| **Endpoint** | `/api/v1/notifications` |
| **Method** | `POST` |
| **Headers** | `Content-Type: application/json`, `Authorization: Bearer <token>` |

**Request Body:**
```json
{
  "studentId": 1042,
  "type": "Placement",
  "message": "Company XYZ is hiring — apply by Friday"
}
```

**Response `201 Created`:**
```json
{
  "success": true,
  "data": {
    "ID": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
    "studentId": 1042,
    "Type": "Placement",
    "Message": "Company XYZ is hiring — apply by Friday",
    "isRead": false,
    "Timestamp": "2026-04-22T17:51:18.000Z"
  }
}
```

**Status Codes:** `201` Created · `400` Bad Request · `401` Unauthorized · `500` Server Error

---

#### 2. Get Notifications (Paginated)

| Field | Value |
|-------|-------|
| **Endpoint** | `/api/v1/notifications?studentId=1042&page=1&limit=20` |
| **Method** | `GET` |
| **Headers** | `Authorization: Bearer <token>` |

**Response `200 OK`:**
```json
{
  "success": true,
  "data": {
    "notifications": [
      {
        "ID": "f47ac10b-...",
        "studentId": 1042,
        "Type": "Placement",
        "Message": "Company XYZ is hiring",
        "isRead": false,
        "Timestamp": "2026-04-22T17:51:18.000Z"
      }
    ],
    "total": 85,
    "page": 1,
    "limit": 20
  }
}
```

**Status Codes:** `200` OK · `401` Unauthorized

---

#### 3. Get Notification by ID

| Field | Value |
|-------|-------|
| **Endpoint** | `/api/v1/notifications/:id` |
| **Method** | `GET` |
| **Headers** | `Authorization: Bearer <token>` |

**Response `200 OK`:**
```json
{
  "success": true,
  "data": {
    "ID": "f47ac10b-...",
    "studentId": 1042,
    "Type": "Result",
    "Message": "Semester results published",
    "isRead": true,
    "Timestamp": "2026-04-20T09:00:00.000Z"
  }
}
```

**Status Codes:** `200` OK · `404` Not Found · `401` Unauthorized

---

#### 4. Mark as Read

| Field | Value |
|-------|-------|
| **Endpoint** | `/api/v1/notifications/:id/read` |
| **Method** | `PATCH` |
| **Headers** | `Authorization: Bearer <token>` |

**Request Body:** _(none required)_

**Response `200 OK`:**
```json
{
  "success": true,
  "data": {
    "ID": "f47ac10b-...",
    "isRead": true,
    "Timestamp": "2026-04-22T17:51:18.000Z"
  }
}
```

**Status Codes:** `200` OK · `404` Not Found · `401` Unauthorized

---

#### 5. Delete Notification

| Field | Value |
|-------|-------|
| **Endpoint** | `/api/v1/notifications/:id` |
| **Method** | `DELETE` |
| **Headers** | `Authorization: Bearer <token>` |

**Response `200 OK`:**
```json
{
  "success": true,
  "data": { "deleted": true, "id": "f47ac10b-..." }
}
```

**Status Codes:** `200` OK · `404` Not Found · `401` Unauthorized

---

### Real-Time Notification Mechanism

#### WebSocket vs Server-Sent Events (SSE)

| Criteria | WebSocket | SSE |
|----------|-----------|-----|
| **Direction** | Bidirectional | Server → Client only |
| **Protocol** | Upgrade from HTTP to WS | Plain HTTP/1.1 |
| **Browser support** | Native | Native (`EventSource`) |
| **Auto-reconnect** | Manual | Built-in |
| **Load balancer** | Requires sticky sessions or special config | Standard HTTP — works out of the box |
| **Complexity** | Higher — needs upgrade handshake, ping/pong | Low |
| **Overhead** | Low binary framing | Slightly higher (text-based) |

#### ✅ Recommendation: **Server-Sent Events (SSE)**

Notifications are **server-to-client** by nature. There is no need for the client to send data upstream over the same connection. SSE requires no special infrastructure, supports automatic reconnect, and works transparently behind all standard HTTP load balancers and reverse proxies (Nginx, AWS ALB).

**WebSocket** would only be warranted if the feature required bidirectional communication (e.g., live chat, collaborative editing).

**SSE Endpoint:**
```
GET /api/v1/notifications/stream?studentId=1042
```

---

## Stage 2 — Database Design

### Database Choice: PostgreSQL ✅

**Why PostgreSQL over MySQL:**

1. **JSONB support** — useful for storing flexible notification metadata without schema changes
2. **Advanced indexing** — partial indexes, expression indexes, GIN indexes for text search
3. **Table partitioning** — range partitioning on `created_at` is mature and well-supported
4. **Full-text search** — built-in, no extra engine needed
5. **ACID compliance** — reliable for write-heavy notification inserts
6. **Better explain/analyze output** — easier query optimization

---

### Database Schema

```sql
-- Students table (referenced from notifications)
CREATE TABLE students (
  id          SERIAL PRIMARY KEY,
  name        VARCHAR(255) NOT NULL,
  email       VARCHAR(255) UNIQUE NOT NULL,
  created_at  TIMESTAMPTZ DEFAULT NOW()
);

-- Notifications table
CREATE TABLE notifications (
  id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  student_id   INTEGER NOT NULL REFERENCES students(id) ON DELETE CASCADE,
  type         VARCHAR(50) NOT NULL CHECK (type IN ('Placement', 'Result', 'Event')),
  message      TEXT NOT NULL,
  is_read      BOOLEAN NOT NULL DEFAULT FALSE,
  created_at   TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at   TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Trigger: auto-update updated_at
CREATE OR REPLACE FUNCTION update_updated_at()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = NOW();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER notifications_updated_at
  BEFORE UPDATE ON notifications
  FOR EACH ROW EXECUTE FUNCTION update_updated_at();
```

---

### ER Diagram Description

```
students
  |id| ←──────────────────────────────────────────┐
  |name|                                           |
  |email|                                          |
                                                   |
notifications                                      |
  |id (PK, UUID)|                                  |
  |student_id (FK) ──────────────────────────────→ students.id|
  |type (Placement | Result | Event)|
  |message|
  |is_read|
  |created_at|
  |updated_at|
```

**Relationship:** One student → many notifications (1:N)

---

### Index Strategy

```sql
-- 1. Composite index: most critical — supports the main fetch query
--    (student_id + is_read + created_at DESC)
CREATE INDEX idx_notifications_student_read_time
  ON notifications (student_id, is_read, created_at DESC);

-- 2. Partial index: only unread rows — smaller, faster for the common case
CREATE INDEX idx_notifications_unread
  ON notifications (student_id, created_at DESC)
  WHERE is_read = FALSE;

-- 3. Type index: supports "all Placement notifications" queries
CREATE INDEX idx_notifications_type_time
  ON notifications (type, created_at DESC);
```

---

### Partitioning Strategy

Use **range partitioning on `created_at`** by month. This keeps hot partitions small, makes archiving (dropping old partitions) cheap, and allows the query planner to prune irrelevant partitions automatically.

```sql
CREATE TABLE notifications (
  id         UUID NOT NULL DEFAULT gen_random_uuid(),
  student_id INTEGER NOT NULL,
  type       VARCHAR(50) NOT NULL,
  message    TEXT NOT NULL,
  is_read    BOOLEAN NOT NULL DEFAULT FALSE,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
) PARTITION BY RANGE (created_at);

CREATE TABLE notifications_2026_04
  PARTITION OF notifications
  FOR VALUES FROM ('2026-04-01') TO ('2026-05-01');

CREATE TABLE notifications_2026_05
  PARTITION OF notifications
  FOR VALUES FROM ('2026-05-01') TO ('2026-06-01');
-- ... one partition per month
```

---

### Example SQL Queries

```sql
-- Fetch unread notifications for a student, newest first
SELECT id, type, message, created_at
FROM notifications
WHERE student_id = 1042
  AND is_read = FALSE
ORDER BY created_at DESC
LIMIT 20 OFFSET 0;

-- Count unread per student (badge count)
SELECT student_id, COUNT(*) AS unread_count
FROM notifications
WHERE is_read = FALSE
GROUP BY student_id;

-- Mark all as read for a student
UPDATE notifications
SET is_read = TRUE, updated_at = NOW()
WHERE student_id = 1042 AND is_read = FALSE;
```

---

## Stage 3 — Query Analysis

### Query Under Review

```sql
SELECT *
FROM notifications
WHERE studentID = 1042
  AND isRead = false
ORDER BY createdAt DESC;
```

---

### Why It Is Slow

1. **No index on `(studentID, isRead, createdAt)`** — the DB performs a full sequential scan of the entire `notifications` table
2. **`SELECT *`** — fetches all columns including large `message` text, increasing I/O
3. **No `LIMIT`** — returns unbounded rows; if a student has 10,000 notifications this sends all of them to the application layer

---

### Complexity Analysis

| Phase | Without Index | With Composite Index |
|-------|--------------|----------------------|
| Filter by studentID + isRead | O(N) full scan | O(log N) B-tree lookup |
| Sort by createdAt | O(K log K) where K = matched rows | O(1) — index is already ordered |
| **Overall** | O(N + K log K) | O(log N + K) |

---

### Proper Indexes

```sql
-- Composite covering index — handles filter + sort in one pass
CREATE INDEX idx_notifications_student_read_time
  ON notifications (student_id, is_read, created_at DESC);

-- Partial index (even better) — only indexes unread rows
CREATE INDEX idx_notifications_unread_partial
  ON notifications (student_id, created_at DESC)
  WHERE is_read = FALSE;
```

**With the partial index**, the query planner:
1. Does an index-only scan on `idx_notifications_unread_partial` for `student_id = 1042`
2. Results are already sorted by `created_at DESC` — no extra sort step
3. With `LIMIT 20`, the DB reads only 20 index entries

---

### Optimized Query

```sql
SELECT id, type, message, is_read, created_at
FROM notifications
WHERE student_id = 1042
  AND is_read = FALSE
ORDER BY created_at DESC
LIMIT 20
OFFSET 0;
```

Changes made:
- `SELECT *` → explicit columns (avoids fetching large `message` unless needed)
- Added `LIMIT` / `OFFSET` for pagination
- Column names match schema (`student_id`, `is_read`, `created_at`)

---

### Why Indexing Every Column Is Bad

1. **Write amplification** — every `INSERT`/`UPDATE`/`DELETE` must update all indexes → 5 indexes = ~5× write cost
2. **Storage overhead** — each index is a separate B-tree on disk; a large table with 10 indexes may use more disk for indexes than data
3. **Query planner confusion** — too many indexes can lead the planner to pick a suboptimal one
4. **Index maintenance cost** — `VACUUM`, `ANALYZE`, and `REINDEX` take much longer

**Rule:** Index columns that appear in `WHERE`, `JOIN ON`, and `ORDER BY` clauses of frequent, slow queries — nothing else by default.

---

### Placement Notifications in the Last 7 Days

```sql
SELECT DISTINCT s.id AS student_id, s.name, s.email
FROM notifications n
JOIN students s ON s.id = n.student_id
WHERE n.type = 'Placement'
  AND n.created_at >= NOW() - INTERVAL '7 days'
ORDER BY s.id;
```

This query benefits from `idx_notifications_type_time` defined in Stage 2.

---

## Stage 4 — Scalability Design

### Problem

Notifications are fetched on every page load → database overwhelmed at scale.

---

### Solution Architecture

```
Client
  │
  ▼
[API Gateway / Load Balancer]
  │
  ├─────────────────────────────────┐
  ▼                                 ▼
[App Server 1]              [App Server 2]     ← Stateless Node.js replicas
  │                                 │
  ▼                                 ▼
[Redis Cache Layer]  ←──────────────┘
  │   Cache hit → return immediately
  │   Cache miss → query DB
  ▼
[PostgreSQL Primary]  ──write──►  [Primary DB]
                      ──read──►   [Read Replica 1]
                                  [Read Replica 2]
```

---

### Redis Caching

```
Cache Keys:
  notifications:student:{studentId}:page:{page}  →  paginated list (TTL: 60s)
  notifications:unread_count:{studentId}          →  badge count    (TTL: 30s)
  notifications:priority:{studentId}              →  Top-10 inbox   (TTL: 60s)
```

**Flow:**

1. Request arrives → check Redis
2. Cache HIT → return immediately (no DB touch)
3. Cache MISS → query DB read replica → store in Redis → return

---

### Cache Invalidation

| Event | Action |
|-------|--------|
| New notification created for student X | `DEL notifications:student:X:*`, `DEL notifications:unread_count:X`, `DEL notifications:priority:X` |
| Notification marked as read | `DEL notifications:student:X:*`, `DEL notifications:unread_count:X` |
| Notification deleted | `DEL notifications:student:X:*` |

Use Redis `SCAN` + `DEL` pattern or tag-based invalidation with Redis Sets to group related keys.

---

### Pagination

All list endpoints accept `?page=1&limit=20`. Combined with caching:

```
GET /api/v1/notifications?studentId=1042&page=1&limit=20
→ Cache key: notifications:student:1042:page:1:limit:20
```

Cursor-based pagination (`?cursor=<last_id>`) is preferred over offset at very high page numbers to avoid `OFFSET` scan costs.

---

### Read Replicas

- All `SELECT` queries route to read replicas via the connection pool
- All `INSERT`/`UPDATE`/`DELETE` route to the primary
- Use `pg-pool` with separate pools for primary and replica, or a proxy like **PgBouncer** or **RDS Proxy**

---

### Tradeoffs

| Solution | Benefit | Tradeoff |
|----------|---------|----------|
| Redis cache | Near-zero DB load for hot data | Stale data possible within TTL window |
| Read replicas | Scales read throughput linearly | Replication lag (usually <100ms) |
| Pagination | Prevents unbounded result sets | Client must implement cursor/page logic |
| Cache invalidation on write | Keeps data fresh | More complex write path; thundering herd on popular keys |

---

## Stage 5 — Message Queue Redesign

### Current Implementation Problems

```python
def notify_all(student_ids, message):
    for student_id in student_ids:
        send_email(student_id, message)    # Blocking — if email fails, DB write skipped
        save_to_db(student_id, message)    # Blocking
        push_to_app(student_id, message)   # Blocking
```

**Failure scenarios:**
- `send_email` throws → loop breaks, remaining students never notified
- If `save_to_db` fails after email sent, data is inconsistent
- No retry logic — transient failures cause permanent notification loss
- **O(N) sequential** — 10,000 students × 3 operations = 30,000 synchronous calls; response time scales linearly

**Reliability issues:**
- No idempotency — retrying the function double-sends emails
- No dead letter handling — failed jobs silently vanish
- No observability — no way to know which students were or weren't notified

---

### Redesigned Architecture

```
API Server
  │
  └──► Publish event to Kafka/RabbitMQ topic: "notification.created"
         │
         ├──► [Email Worker]     (consumer group: email-workers)
         │       └── Retries on failure → DLQ after 3 attempts
         │
         ├──► [DB Writer Worker] (consumer group: db-workers)
         │       └── Idempotent upsert via notification ID
         │
         └──► [Push Worker]      (consumer group: push-workers)
                 └── Retries on failure → DLQ after 3 attempts
```

---

### Production-Ready Pseudocode (JavaScript / Node.js style)

```javascript
// ── Producer (API layer) ──────────────────────────────────────────────────────

async function broadcastNotification(studentIds, message, type) {
  const events = studentIds.map((studentId) => ({
    key: String(studentId),
    value: JSON.stringify({
      notificationId: uuidv4(),   // Idempotency key
      studentId,
      type,
      message,
      timestamp: new Date().toISOString(),
    }),
  }));

  await kafkaProducer.sendBatch({ topic: 'notification.created', messages: events });
  logger.info('Notification events published', { count: events.length });
}

// ── Email Worker ──────────────────────────────────────────────────────────────

async function emailWorker(message) {
  const { notificationId, studentId, type, message: body } = JSON.parse(message.value);

  // Idempotency check: skip if already processed
  const alreadySent = await emailSentStore.exists(notificationId);
  if (alreadySent) {
    logger.info('Duplicate email event skipped', { notificationId });
    return;
  }

  try {
    await sendEmail(studentId, body);
    await emailSentStore.mark(notificationId);
    logger.info('Email sent', { notificationId, studentId });
  } catch (err) {
    logger.error('Email send failed', { notificationId, error: err.message });
    throw err; // Kafka/RabbitMQ will retry (up to maxRetries)
  }
}

// ── DB Writer Worker ──────────────────────────────────────────────────────────

async function dbWorker(message) {
  const event = JSON.parse(message.value);

  // Upsert — safe to retry; duplicate writes are no-ops
  await db.query(
    `INSERT INTO notifications (id, student_id, type, message, created_at)
     VALUES ($1, $2, $3, $4, $5)
     ON CONFLICT (id) DO NOTHING`,
    [event.notificationId, event.studentId, event.type, event.message, event.timestamp]
  );

  logger.info('Notification saved to DB', { id: event.notificationId });
}

// ── Retry + DLQ configuration (Kafka) ────────────────────────────────────────
// consumer.subscribe({ topic: 'notification.created' })
// retryPolicy: { retries: 3, initialRetryTime: 300ms, factor: 2 }
// onFailure: publish to topic 'notification.created.dlq'

// ── DLQ Monitor ──────────────────────────────────────────────────────────────

async function dlqMonitor(message) {
  const event = JSON.parse(message.value);
  logger.error('Notification entered DLQ — manual intervention required', {
    notificationId: event.notificationId,
    studentId: event.studentId,
  });
  // Alert ops team via PagerDuty / Slack webhook
  await alertOpsTeam(event);
}
```

**Why Kafka over RabbitMQ for this use case:**
- Kafka retains messages on disk — workers can replay if they go down
- Fan-out to multiple consumer groups (email, DB, push) from one topic natively
- Better throughput for high-volume campus-wide broadcasts
- RabbitMQ is simpler and preferred for low-volume, RPC-style workloads

---

## Stage 6 — Priority Inbox (Min-Heap)

See implementation in:
- `src/utils/priorityInbox.js` — complete working code
- `tests/priorityInbox.test.js` — unit tests

---

### Priority Rules

| Type | Weight |
|------|--------|
| Placement | 3 |
| Result | 2 |
| Event | 1 |

**Composite score formula:**
```
score = typePriority × 10^13 + timestampMs
```

Multiplying type priority by `10^13` ensures type always dominates. Timestamp in milliseconds provides the recency tiebreaker within the same type.

---

### Algorithm: Top-K with Min-Heap

```
For each notification in the stream:
  1. Compute score
  2. If heap.size < K → push
  3. Else if score > heap.min → heap.pop(); heap.push(new item)

After all N notifications:
  heap.toSortedArray() → Top K, highest score first
```

**Time Complexity:**
- Building from N items: **O(N log K)** — since K=10, this is effectively **O(N)**
- Live insertion of one new notification: **O(log K) ≈ O(1)**

**Space Complexity: O(K)** — the heap never holds more than K=10 items

---

### Sample Input

```json
[
  { "ID": "1", "Type": "Event",     "Message": "Sports Day",         "Timestamp": "2026-04-22 17:51:18" },
  { "ID": "2", "Type": "Placement", "Message": "Google is Hiring",   "Timestamp": "2026-04-21 09:00:00" },
  { "ID": "3", "Type": "Result",    "Message": "Sem 6 Results Out",  "Timestamp": "2026-04-22 10:00:00" },
  { "ID": "4", "Type": "Placement", "Message": "Microsoft Hiring",   "Timestamp": "2026-04-22 14:00:00" },
  { "ID": "5", "Type": "Event",     "Message": "Annual Fest",        "Timestamp": "2026-04-20 08:00:00" }
]
```

### Sample Output (Top 5, sorted by priority)

```json
[
  { "ID": "4", "Type": "Placement", "Message": "Microsoft Hiring",  "Timestamp": "2026-04-22 14:00:00", "score": 30001745400000000 },
  { "ID": "2", "Type": "Placement", "Message": "Google is Hiring",  "Timestamp": "2026-04-21 09:00:00", "score": 30001745229600000 },
  { "ID": "3", "Type": "Result",    "Message": "Sem 6 Results Out", "Timestamp": "2026-04-22 10:00:00", "score": 20001745386000000 },
  { "ID": "1", "Type": "Event",     "Message": "Sports Day",        "Timestamp": "2026-04-22 17:51:18", "score": 10001745401878000 },
  { "ID": "5", "Type": "Event",     "Message": "Annual Fest",       "Timestamp": "2026-04-20 08:00:00", "score": 10001745142000000 }
]
```

**Observation:** Both Placement notifications rank above Result regardless of timestamp. Within Placement, Microsoft (newer) ranks above Google (older). ✅

---

## Assumptions

1. Authentication is required on all notification endpoints; JWT middleware should be plugged in at the route level
2. The in-memory store (`notificationStore.js`) is a stand-in; replace with a PostgreSQL adapter using `pg` or `sequelize` in production
3. For SSE scaling across multiple Node.js instances, use Redis Pub/Sub to fan out push events to all instances
4. Kafka/RabbitMQ broker setup and credentials are environment-specific; pseudocode uses a generic client interface
5. Student IDs are integers matching an existing `students` table; no student creation logic is included in this microservice

---

## Git Commit Plan

```
feat: initialize project structure for Task 1 and Task 2
feat(task1): add Winston logger and request logger middleware
feat(task1): implement 0/1 knapsack DP algorithm with backtracking
feat(task1): add evaluation service HTTP client (axios)
feat(task1): implement maintenance scheduler service and controller
feat(task1): wire up Express routes and app entry point
test(task1): add unit tests for knapsack algorithm (happy path + edge cases)
feat(task2): add SSE manager for real-time notification push
feat(task2): implement min-heap and priority inbox service (Stage 6)
feat(task2): implement notification CRUD service and controller
feat(task2): wire up notification routes and app entry point
test(task2): add unit tests for priority inbox and min-heap
docs: add Notification_System_Design.md (all 6 stages)
docs: add README for Task 1 and Task 2
chore: add .env.example and .gitignore
```

---

## Screenshots Checklist

Before submission, capture:

- [ ] `npm test` output for Task 1 — all knapsack tests passing with coverage
- [ ] `npm test` output for Task 2 — all priority inbox tests passing with coverage
- [ ] `GET /api/v1/maintenance/schedule` response in Postman/Insomnia
- [ ] `POST /api/v1/notifications` creating a notification
- [ ] `GET /api/v1/notifications/priority?studentId=1042` showing Top 10
- [ ] SSE stream in browser DevTools (Network tab → EventStream)
- [ ] Server logs showing Winston structured output (no console.log)
- [ ] Project folder structure (`tree` command output)
- [ ] Health check endpoints responding `200 OK`
