# 10 Billion Accounts: Username and Email Uniqueness Service

**Document type:** System design (reference design, not benchmarked)
**Problem:** Quickly and reliably check whether a username or email is already taken during signup, supporting up to 10 billion accounts.

> **How to read the numbers in this document:** every figure (sizes, traffic, latency, cache TTLs) is an *assumption or estimate* with its calculation shown. Nothing here has been load-tested. The code is a reference sketch and has not been executed.
>
> **How to read provider-specific statements:** items marked **[VERIFY]** describe behavior or limits of a managed service (for example DynamoDB) or of a mail provider that must be confirmed against current official documentation before relying on them. They are collected in Section 25.4.

---

## 1. Problem Statement

During signup a user enters a username and an email address. The system must:

1. Tell them quickly whether each is already taken (**availability check**).
2. When they submit, give each normalized username and email to **exactly one** account (**claim**).

It must keep working at up to 10 billion accounts, under concurrent signups, retries, machine failures, and abusive traffic.

**Core tension:** answers must be *fast* but never *wrong*. Speed invites shortcuts (caches, approximations), and shortcuts can create duplicates. This design resolves the tension by splitting the work in two:

| Path | Purpose | May be wrong? |
|---|---|---|
| **Fast path (hint)** | Typeahead UX: "probably taken / probably free" | Yes, it decides nothing |
| **Slow path (truth)** | Atomic conditional write in a durable store | **No**, it decides ownership |

---

## 2. Goals and Non-Goals

### Goals

- **G1.** A normalized username or email belongs to at most one account, under concurrency, retries, and failures.
- **G2.** Availability checks are fast enough for typeahead.
- **G3.** Capacity grows by adding machines or partitions, not by enlarging one machine.
- **G4.** The cache can be empty, down, or wrong without affecting correctness.
- **G5.** Retries and double-clicks never create duplicate accounts.
- **G6.** Reduce username/email enumeration abuse.

### Non-Goals

- Login, sessions, password reset, MFA.
- Email verification flow (mentioned only where it affects the design).
- Username suggestions and prefix search.
- Detailed multi-region active-active design (see Sections 11.6 and 23).
- Bot and fraud detection beyond rate limiting.
- Exact cost modelling or vendor benchmarking.

---

## 3. Functional Requirements

| ID | Requirement | Example |
|---|---|---|
| F1 | Username availability check | User types `rahul123`; UI shows available or taken. |
| F2 | Email availability check (hint) | Signup form flags an already-registered email, subject to the privacy limits in Section 21. |
| F3 | Atomic claim at signup | Two users submit `rahul123` simultaneously: exactly one succeeds. |
| F4 | Normalization | `Rahul`, `rahul`, `RAHUL` are one username. `a.b+x@gmail.com` and `ab@gmail.com` are one email (Gmail rule only, Section 12.3). |
| F5 | Both identifiers unique | Username free but email taken: signup fails and the username stays free. |
| F6 | Duplicate and retry safety | A double-click or network retry yields one account and a consistent response. |
| F7 | Release on deletion | Deleted accounts release identifiers according to a policy (Section 14.6). |
| F8 | Reserved names | `admin`, `root`, `support` and similar cannot be registered. |

**Rule:** an availability answer is never a promise. Only the claim in F3 decides ownership.

---

## 4. Non-Functional Requirements

| ID | Requirement | Meaning here |
|---|---|---|
| N1 | **Correctness (highest priority)** | No duplicate normalized username or email, whatever fails. |
| N2 | Low latency | Availability check target: p99 around 100 ms. Claim may take a few hundred ms because it happens once per signup. These are **targets to validate by load testing**, not measurements. |
| N3 | High availability | Loss of one node or availability zone does not stop signups. If correctness and availability conflict, return an error rather than risk a duplicate. |
| N4 | Horizontal scalability | Add machines or partitions to grow. |
| N5 | Durability | A committed claim survives crashes and failovers. |
| N6 | Consistency | **Strong** for claims; **eventual** is acceptable for hints. |
| N7 | Security and privacy | Resist enumeration; do not store raw emails in the registry. |
| N8 | Observability | Detect slow paths, conflict spikes, hot partitions, orphaned claims. |
| N9 | Idempotency | Repeating a request yields the same outcome. |

N1 conflicts with N2 and N3. The design always resolves the conflict in favor of N1.

---

## 5. Assumptions and Capacity Estimation

All values are assumptions chosen to size the design. Revisit them with real data.

### 5.1 Data size

| Item | Assumption / calculation | Result |
|---|---|---|
| Accounts | Given | 10,000,000,000 |
| Registry keys | 1 username + 1 email per account | 20,000,000,000 |
| Bytes per registry item | Username ~12 B (or email hash 32 B) + account ID ~8-16 B + small metadata, rounded | ~50 B |
| Raw data | 20 x 10^9 x 50 B | ~1 TB |
| With index and storage overhead | Assumed 2x | ~2 TB |
| With replication | 3 copies | ~6 TB |

The 2x factor is an assumption. Managed stores add per-item overhead that must be checked against provider documentation before quoting cost or size.

### 5.2 Traffic

| Item | Assumption / calculation | Result |
|---|---|---|
| New accounts | 500 million per year | |
| Average signups/sec | 500 x 10^6 / (365 x 86,400 = 31.5 x 10^6 s) | ~16/s |
| Peak signups/sec | 10x average | ~160/s |
| Availability checks per signup | ~20 (typing and retries) | |
| Average checks/sec | 16 x 20 | ~320/s |
| Peak checks/sec | 160 x 20 | ~3,200/s |
| Design target for checks | Headroom for bots and spikes | ~10,000/s |
| Read : write ratio | | ~20 : 1 |

### 5.3 Cache size

~100 million hot keys x ~100 B (key plus Redis overhead) = ~10 GB. This is an assumption about the hot subset.

### 5.4 What the numbers tell us

- **Raw throughput is not the hard part.** ~160 claims/sec is small.
- The hard parts are **correctness under concurrency and failure**, **predictable latency over a large dataset**, and **operating a multi-TB store**.
- Therefore, sharding is justified by **size, availability, and growth**, not by throughput.

---

## 6. High-Level System Architecture

Three layers:

1. **Application layer:** stateless Node.js/Express services. They validate, normalize, route, and orchestrate. They store nothing.
2. **Hint layer:** Redis for availability hints and rate-limit counters. Not a source of truth.
3. **Source of truth:** durable, replicated, sharded stores that support **conditional writes**: Username Registry, Email Registry, Claim Journal, Idempotency Store, and a separate Accounts DB.

> **Two databases, no shared transaction.** The registry (a conditional-write key-value store) and the Accounts DB may be **separate databases**, possibly different technologies. No single transaction can span "claim the username and email" and "create the account". The design stays correct anyway by using a claim lifecycle (`PENDING` to `ACTIVE`), idempotent steps, and a reconciler (Section 20).

| Component | Responsibility | If absent |
|---|---|---|
| API Gateway + Load Balancer | TLS, WAF, rate limiting, traffic distribution | No abuse protection; uneven load |
| Signup Service (stateless) | Runs the flow end to end | Nothing orchestrates; stateful servers would hinder scaling |
| Validator + Normalizer | Shape checks, canonical form, reserved names | `Rahul` and `rahul` become two keys; uniqueness breaks |
| Shard Router | Maps key hash to partition (inside the store if managed) | Scatter-gather queries |
| Redis | Fast hints, rate counters | More registry reads and cost; correctness unaffected |
| Username Registry | `normalized_username -> account_id` with status `PENDING` or `ACTIVE`, via conditional write | No username uniqueness |
| Email Registry | `hash(normalized_email) -> account_id` with the same lifecycle | No email uniqueness |
| Claim Journal | One small entry per in-flight signup, listing its two claims | Reconciler could not find or safely clean up orphaned claims |
| Idempotency Store | Remembers request outcomes by key, with an HMAC fingerprint of the payload | Retries may be processed twice; key reuse with a different payload goes undetected |
| Accounts DB | Profile, password hash, account status. Assumed to be a **separate database** from the registry | Registry would carry unrelated data |
| Reconciler Job | Aborts stale uncommitted claims, or finalizes committed ones | Names can be stuck forever |
| Observability | Metrics, logs, alerts | Failures go unnoticed |

---

## 7. Mermaid Architecture Diagram

```mermaid
flowchart TB
    subgraph CLIENT["Client"]
        W["Web / Mobile App"]
    end

    subgraph EDGE["Edge layer"]
        GW["API Gateway + Load Balancer<br/>TLS, WAF, rate limiting"]
    end

    subgraph APP["Application layer - stateless, horizontally scaled"]
        SVC["Signup Service<br/>Node.js / Express"]
        NORM["Validator + Normalizer"]
        ROUTER["Shard Router<br/>hash of key to partition"]
    end

    subgraph HINT["Hint layer - NOT source of truth"]
        REDIS[("Redis<br/>availability hints, rate counters")]
    end

    subgraph TRUTH["Source of truth - durable, replicated, conditional writes"]
        UREG[("Username Registry<br/>PENDING or ACTIVE claims")]
        EREG[("Email Registry<br/>PENDING or ACTIVE claims")]
        JRN[("Claim Journal<br/>in-flight signups")]
        IDEM[("Idempotency Store<br/>key, HMAC fingerprint, result")]
        ACC[("Accounts DB<br/>separate database")]
    end

    subgraph OPS["Background and operations"]
        REC["Reconciler Job<br/>abort or finalize stale claims"]
        OBS["Metrics, Logs, Alerts"]
    end

    W -->|HTTPS| GW
    GW --> SVC
    SVC --> NORM
    NORM --> ROUTER

    SVC -->|"1. hint lookup"| REDIS
    SVC -->|"2. begin / complete"| IDEM
    ROUTER -->|"3. claim and commit transactions"| UREG
    ROUTER -->|"3. claim and commit transactions"| EREG
    ROUTER -->|"3. journal entry"| JRN
    SVC -->|"4. create and activate account"| ACC
    SVC -.->|"5. best-effort update"| REDIS

    REC -.->|read stale entries| JRN
    REC -.->|conditional release| UREG
    REC -.->|conditional release| EREG
    REC -.->|activate or clean up| ACC
    SVC -.-> OBS
    REC -.-> OBS

    classDef truth fill:#e1f5ee,stroke:#0f6e56,color:#04342c
    classDef hint fill:#faeeda,stroke:#854f0b,color:#412402
    classDef app fill:#e6f1fb,stroke:#185fa5,color:#042c53
    class UREG,EREG,JRN,IDEM,ACC truth
    class REDIS hint
    class SVC,NORM,ROUTER app
```

Green is truth, yellow is hint, blue is stateless code. **No arrow goes from Redis to a claim.** The registry and the Accounts DB are separate boxes on purpose: no transaction spans them.

---

## 8. Complete Signup Flow

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant S as Signup Service
    participant I as Idempotency Store
    participant REG as Registry + Journal
    participant A as Accounts DB (separate)
    participant R as Redis

    U->>S: POST /v1/signup + Idempotency-Key
    S->>S: validate, normalize, derive accountId from key
    S->>I: begin(key, payload) with HMAC fingerprint

    alt same key but different payload
        S-->>U: 422 IDEMPOTENCY_KEY_REUSED
    else already COMPLETED
        S-->>U: stored response, no new work
    else IN_PROGRESS and lock still valid
        S-->>U: 409 REQUEST_IN_PROGRESS
    else new key or lock expired after crash
        S->>REG: STEP 1 claim transaction: username PENDING, email PENDING, journal entry
        alt username or email owned by another account
            REG-->>S: ConditionalCheckFailed
            S->>I: complete(key, 409)
            S-->>U: 409 USERNAME_TAKEN or EMAIL_TAKEN
        else transient failure such as conflict or throttling
            S->>I: release lock
            S-->>U: 503 retry with the same key
        else claims held as PENDING
            S->>A: STEP 2 create account with status PENDING
            S->>REG: STEP 3 commit transaction: both claims PENDING to ACTIVE
            alt commit rejected because reconciler already aborted
                S->>I: release lock
                S-->>U: 503 retry with the same key
            else commit succeeded (the commit point)
                S->>A: STEP 4 activate account
                S->>REG: STEP 5 delete journal entry
                S->>I: STEP 6 complete(key, 201)
                S-)R: STEP 7 SET u:rahul123 taken (best effort)
                S-->>U: 201 accountId, username
            end
        end
    end
```

**Step by step**

1. The client generates a random `Idempotency-Key` (UUID) and sends the signup request.
2. The service validates shape, normalizes the username and email (Section 12.3), and derives `accountId` deterministically from the key.
3. `begin()` conditionally writes an `IN_PROGRESS` idempotency record that stores an **HMAC fingerprint** of the payload (Section 14.4). Completed: return the stored response. Running: `409`. Same key with a different payload: `422`.
4. **Step 1, claim:** one store transaction writes the username claim and the email claim as `PENDING` (each conditional: "absent, or already owned by this `accountId`") and adds a journal entry.
5. **Step 2, create account:** the account row is written to the Accounts DB with status `PENDING` (conditional on `accountId`, so a retry is harmless). It cannot be used to log in yet.
6. **Step 3, commit:** one store transaction flips both claims to `ACTIVE`, conditional on them still being `PENDING` (or already `ACTIVE`) for this `accountId`. **This is the commit point.**
7. **Steps 4 to 7:** activate the account, delete the journal entry, record `201` in the idempotency store, update the cache best-effort, and respond.

If the process dies anywhere between steps, Section 20 explains exactly what is left behind and how it is repaired.

---

## 9. Username and Email Availability Check

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant GW as Gateway
    participant S as Signup Service
    participant R as Redis
    participant REG as Username Registry

    U->>GW: GET /v1/availability/username?value=Rahul123
    GW->>GW: rate limit check
    GW->>S: forward
    S->>S: normalize to "rahul123"
    S->>R: GET u:rahul123

    alt cache hit
        R-->>S: "taken" or "free"
    else cache miss or Redis down
        S->>REG: strongly consistent read
        REG-->>S: exists or not
        S->>R: SET with TTL (taken 1h, free 5s)
    end

    S-->>U: 200 available true/false, isHint true
```

- The response always carries `isHint: true`.
- A "free" answer is not a reservation. Between the check and the signup, someone else may claim the name.
- A `PENDING` claim counts as taken: the item exists in the registry.
- If Redis is down, the service reads the registry directly, with rate limiting and a circuit breaker to protect it.
- Email checks work the same way but use the hashed normalized email as the key, and have stricter rate limits (Section 21).

---

## 10. REST API Design

| Method | Path | Purpose | Success |
|---|---|---|---|
| `GET` | `/v1/availability/username?value=...` | Username hint | `200` |
| `POST` | `/v1/availability/email` | Email hint (POST body keeps emails out of URLs and access logs) | `200` |
| `POST` | `/v1/signup` | Atomic claim and account creation | `201` |

All errors use one format: `{ "error": { "code", "message", "details?", "requestId" } }`. Every response carries `X-Request-Id`.

### 10.1 Username availability

```
GET /v1/availability/username?value=Rahul123

200 OK
{ "username": "rahul123", "available": false, "isHint": true }
```

```
GET /v1/availability/username?value=ad

422 Unprocessable Entity
{ "error": { "code": "USERNAME_INVALID", "message": "Username not allowed", "requestId": "4b1e..." } }
```

### 10.2 Email availability

```
POST /v1/availability/email
{ "email": "Rahul@Example.com" }

200 OK
{ "available": false, "isHint": true }
```

### 10.3 Signup

```
POST /v1/signup
Idempotency-Key: 3f1c2a9e-7b1d-4e2a-9c55-2d7e1f0a8b11
Content-Type: application/json

{ "username": "Rahul123", "email": "Rahul@Example.com", "password": "S3cure-pass!" }
```

```
201 Created
{ "accountId": "acc_9f2c4d1a7b3e...", "username": "rahul123" }
```

```
409 Conflict
{ "error": { "code": "USERNAME_TAKEN", "message": "Already taken", "requestId": "4b1e..." } }
```

```
400 Bad Request
{ "error": { "code": "VALIDATION_ERROR", "message": "Invalid input",
  "details": [{ "field": "email", "message": "Invalid email" }], "requestId": "4b1e..." } }
```

**Retry and key-reuse responses**

```
POST /v1/signup   (same Idempotency-Key, same body, first attempt still running)

409 Conflict
Retry-After: 2
{ "error": { "code": "REQUEST_IN_PROGRESS", "message": "Same request is still being processed", "requestId": "..." } }
```

```
POST /v1/signup   (same Idempotency-Key, DIFFERENT body)

422 Unprocessable Entity
{ "error": { "code": "IDEMPOTENCY_KEY_REUSED", "message": "Key already used with a different request", "requestId": "..." } }
```

```
POST /v1/signup   (transient store failure, nothing is lost)

503 Service Unavailable
Retry-After: 1
{ "error": { "code": "TEMPORARILY_UNAVAILABLE", "message": "Retry with the same Idempotency-Key", "requestId": "..." } }
```

### 10.4 Status codes

| Code | When |
|---|---|
| `200` | Availability answer. "Taken" is a valid answer, not an error. |
| `201` | Signup succeeded. |
| `400` | Malformed input, or missing `Idempotency-Key`. |
| `409` | Username or email taken, or the same request is still in progress. |
| `422` | Username rule failure, or idempotency key reused with a different body. |
| `429` | Rate limited. |
| `503` | Registry or Accounts DB unavailable, transaction conflict, or commit rejected after an abort. **Safe to retry with the same key.** |
| `500` | Unexpected error. Internals are logged, never returned. |

### 10.5 Validation layers

1. **Shape validation** (schema library such as zod): types, lengths, email format, 10 KB body limit.
2. **Rule validation** (normalizer): allowed characters, reserved names, email policy.
3. **Database conditional write:** the only layer that guarantees uniqueness.

Requests that fail validation never reach `begin()`, so they create no idempotency record.

---

## 11. Database Selection and Justification

### 11.1 What the store must do

The registry needs one operation: **"insert if absent", atomically, durably, strongly consistent, and sharded.** It does not need joins, rich queries, or ad-hoc analytics.

### 11.2 Comparison

| | PostgreSQL | MySQL | MongoDB | Managed distributed KV (e.g. DynamoDB) | Cassandra |
|---|---|---|---|---|---|
| Unique enforcement | `UNIQUE` index | `UNIQUE` index | Unique index | Conditional write (`attribute_not_exists`) on the primary key | Lightweight transactions (LWT) |
| Sharding | Not built in (Citus or manual) | Not built in (Vitess or manual) | Built in; a unique index is enforced cluster-wide only if it includes the shard key | Built in, automatic | Built in |
| Failover | Replica promotion; async replication can lose recent writes | Same | Replica-set election; write concern matters | Automatic, replicated | Automatic |
| Operational burden at multi-TB | High | High | Medium | Low (managed) | High |
| Fit for "insert if absent" | Good on one node | Good on one node | Good with the right shard key | Very good | Risky: default eventual consistency, LWT is slower and can contend |

### 11.3 Recommendation

**A managed distributed key-value store with conditional writes (for example Amazon DynamoDB) as the uniqueness registry**, with account details in a separate Accounts DB.

Why:

1. The workload is exactly "insert if absent" by key.
2. Partitioning, replication, and failover are handled by the provider, so we do not operate dozens of shards ourselves.
3. Conditional writes are atomic per item, and transactions cover the multi-item case (Section 11.5).
4. Our write volume (~160/s peak assumption) should be far below typical provider limits **[VERIFY]**.

**Equally reasonable alternatives:** PostgreSQL with Citus (cloud-neutral, familiar SQL), CockroachDB or Spanner (stronger multi-region semantics), MongoDB (familiar; needs careful shard key and write concern).

### 11.4 Limitations of this choice

- **Vendor lock-in:** the data model is simple, which eases migration, but the transaction API and operations are provider-specific.
- **Transaction cost:** transactional writes cost more than plain writes. Acceptable at ~160 signups/sec.
- **Hot partitions:** one very hot key can throttle its partition (Section 18.3).
- **Limited query flexibility:** no prefix search or suggestions from this store.
- **Cost at 20 billion items** has not been modelled. No figure is claimed.
- **Uniqueness is not automatic.** It exists only because the identifier is the primary key and every claim uses a conditional write (Section 11.5).
- **Multi-region:** uniqueness does **not** extend across regions by default. See Section 11.6.

### 11.5 What DynamoDB does, and does not, guarantee for this design

This section states the assumptions precisely, so the design does not over-claim. All entries are **[VERIFY]** against current AWS documentation.

**What the design relies on**

| Capability | Precise meaning | How the design uses it |
|---|---|---|
| **Conditional write** | A `PutItem`, `UpdateItem`, or `DeleteItem` with a `ConditionExpression`. The condition is evaluated against the item's current state and the write is applied only if it holds, as one atomic operation on that item. Otherwise it fails with `ConditionalCheckFailedException`. Writes to a single item are serialized. | The claim: "create this key only if absent, or already mine". |
| **Primary key uniqueness** | An item is identified by its primary key. DynamoDB has **no `UNIQUE` constraint on non-key attributes**. | Uniqueness comes from making the **normalized identifier itself the primary key** of its own table. This is why username and email are separate registries. |
| **Transactional write** (`TransactWriteItems`) | Groups several writes, optionally across tables in the same region and account, into one all-or-nothing operation. Each item can carry its own condition. If any condition fails or the transaction conflicts with another, none of the writes apply and the call fails with `TransactionCanceledException`. | The claim transaction and the commit transaction (Sections 15.4 and 15.5). |
| **Cancellation reasons** | A cancelled transaction reports a per-item reason, for example `ConditionalCheckFailed`, `TransactionConflict`, or `ThrottlingError`. | The service must **distinguish "taken" (business conflict) from "retry" (infrastructure or contention)**. Only `ConditionalCheckFailed` means taken. |
| **Strongly consistent reads** | Reads are eventually consistent by default. A strongly consistent read must be requested explicitly, and is not available on global secondary indexes or from a replica in another region. | Registry reads on cache miss, and reconciler reads of claims. |
| **TTL expiry** | TTL deletion is a background process, not instantaneous. | Correctness never depends on TTL. Locks use an explicit `lockUntil` timestamp. |

**What the design does NOT assume DynamoDB provides**

1. **Global uniqueness across regions.** Not provided by default (Section 11.6).
2. **Atomicity across DynamoDB and a different Accounts DB.** No such transaction exists if they are different databases.
3. **That a transaction is always accepted.** It can be cancelled for reasons unrelated to the data (conflict, throttling), so the service must retry safely.
4. **Unlimited transaction size or free transactions.** There are per-transaction item and size limits, and transactional writes cost more than plain writes **[VERIFY current limits]**.
5. **Protection against restore-induced loss.** A point-in-time restore returns the table to an earlier state, silently dropping later claims. After any restore, registry and accounts must be reconciled before taking traffic (Section 20.6).

### 11.6 Single authoritative writer, and multi-region limits

The correctness argument in Section 16.4 rests on one assumption:

> **For any key, exactly one authoritative location evaluates conditional writes at a time.**

Within **one region** of a managed store, this is the provider's responsibility: each item is served by one partition whose writes are serialized and replicated across availability zones. The design relies only on the documented guarantee ("conditional writes on one item are atomic and serialized") and on nothing about internal partition mechanics **[VERIFY]**.

**Across regions this assumption can fail.** If the registry is a multi-active replicated table (for example DynamoDB global tables in their default mode), then:

1. Region A and Region B can each accept a write for `rahul123` at the same time.
2. Each region evaluates the condition against **its own local replica**, which has not yet seen the other write, so **both succeed locally**.
3. Replication then reconciles them (typically last-writer-wins), silently overwriting one claim.
4. Two users were told "success" for the same name.

So **multi-active global tables are not used as the uniqueness authority**. Options:

| Option | How uniqueness is preserved | Cost |
|---|---|---|
| **Home region per key (recommended starting point)** | Every claim for a key is routed to that key's home region, which is the single authoritative writer. Other regions serve hints from replicas or caches. | Extra latency for remote users on the one-time claim. If a home region is down, claims for its keys fail (correctness over availability). |
| Single-region registry | One region is authoritative for all keys. | Simple, but the whole claim path is bound to one region. |
| A multi-region strong-consistency mode, if the provider offers one | Provider coordinates writes across regions. | Higher write latency, and feature restrictions (for example around transactions or TTL) must be checked **[VERIFY]**. This design does not depend on it. |

This document does **not** claim that DynamoDB (or any store) automatically guarantees global uniqueness. Global uniqueness holds here only because of the key-to-single-owner routing described above.

---

## 12. Database Schema and Indexing Strategy

### 12.1 Tables

**`usernames`** (Username Registry)

| Attribute | Type | Notes |
|---|---|---|
| `pk` | string | Normalized username. **Partition key.** |
| `accountId` | string | Owner |
| `status` | string | `PENDING` (claimed, signup not committed) or `ACTIVE` (committed) |
| `createdAt` | number | When first claimed |

**`emails`** (Email Registry)

| Attribute | Type | Notes |
|---|---|---|
| `pk` | string | Hash of the normalized email. **Partition key.** |
| `accountId` | string | Owner |
| `status` | string | `PENDING` or `ACTIVE` |
| `createdAt` | number | When first claimed |

**`claim_journal`** (in-flight signups only)

| Attribute | Type | Notes |
|---|---|---|
| `pk` | string | `accountId`. Partition key. |
| `usernameKey` | string | Normalized username claimed |
| `emailKey` | string | Email registry key claimed |
| `createdAt` | number | Refreshed when a retry re-runs Step 1. Used by the reconciler. |

An entry exists from Step 1 until Step 5 of a signup, so the table holds only signups currently in flight or stuck.

**`accounts`** (Accounts DB, assumed separate from the registry)

| Attribute | Type | Notes |
|---|---|---|
| `pk` | string | `accountId`. Partition key. |
| `status` | string | `PENDING` (created, not committed) or `ACTIVE`. **Only `ACTIVE` accounts may log in.** |
| `username`, `usernameNorm` | string | Display and normalized forms |
| `email` | string | Address as submitted (trimmed), used for delivery. PII. |
| `emailKey` | string | Same key as the registry |
| `passwordHash` | string | Argon2 hash |
| `createdAt` | number | |

**`idempotency`**

| Attribute | Type | Notes |
|---|---|---|
| `pk` | string | Idempotency key |
| `fp` | string | **HMAC-SHA-256 fingerprint** (hex) of the submitted payload. The raw password is never stored. |
| `fpKeyId` | string | Which HMAC key produced `fp` (supports rotation) |
| `status` | string | `IN_PROGRESS` or `COMPLETED` |
| `lockUntil` | number | Expiry of the in-progress lock |
| `response` | map | Stored status and body (never contains the password) |
| `ttl` | number | Cleanup time (24 h) |

### 12.2 Indexing

- The **primary key is the uniqueness mechanism.** No secondary index is needed for claims or checks.
- The reconciler reads the **claim journal**, which contains only in-flight signups, so it needs no secondary index on the large registries. Even a periodic scan of the journal should be small. **[VERIFY]** against real in-flight volume. If it grows, use time-bucketed keys.
- In a SQL implementation (PostgreSQL/Citus or MySQL/Vitess) the equivalent is `UNIQUE (username_norm)` and `UNIQUE (email_key)`, with the **shard key equal to the unique column** so the constraint is enforceable inside one shard.

### 12.3 Normalization rules

Normalization runs **before** any lookup, cache access, or claim. It exists only to decide **"are these two strings the same identifier?"**. It does not prove mailbox ownership (Section 21).

#### Username

Unicode NFKC, trim, lowercase, allow only `[a-z0-9_.]` with length 3 to 30 (rejects most look-alike characters), reject reserved names.

```js
export function normalizeUsername(raw) {
  const u = raw.normalize("NFKC").trim().toLowerCase();
  if (!/^[a-z0-9_.]{3,30}$/.test(u)) return null;
  if (RESERVED.has(u)) return null;
  return u;
}
```

#### Email: review of the earlier approach

The earlier rule was "lowercase everything, and for Gmail drop dots and `+tag`". Review findings:

| Finding | Assessment |
|---|---|
| Gmail ignores dots in the local part and delivers `name+tag@gmail.com` to `name@gmail.com` | Correct for consumer `gmail.com` addresses. **[VERIFY]** against Google's current documentation. |
| `googlemail.com` is an alias domain of `gmail.com` | Reasonable to fold. **[VERIFY]** |
| Custom domains whose mail is hosted by Google (for example Google Workspace) | **Not** covered by the `gmail.com` rule. Dot and tag behavior is not guaranteed to match. Treat as "other provider". |
| Applying the same dot or `+tag` stripping to **all** providers | **Wrong.** Many providers treat dots as significant. `+` can be an ordinary character at some providers, and some providers use a different subaddress delimiter. Stripping would merge **distinct real mailboxes** into one key. |
| `NFKC` on the whole address | Insufficient for the domain (internationalized domains need IDNA/punycode conversion) and unnecessary for the local part if the local part is restricted to ASCII. |
| `split("@")` | Mishandles addresses with zero or several `@`. A leading `+` could also leave an empty local part after tag stripping. |
| Case folding the local part | Technically the local part is case-sensitive in the RFC, but essentially all providers treat it as case-insensitive. Lowercasing is standard practice. Accepted as a policy decision. |

#### Why provider-specific rules must not be applied universally

The two possible errors are **not symmetric**:

| Error | Effect | Severity |
|---|---|---|
| **Under-normalizing** (treat `a.b@x.com` and `ab@x.com` as different when they are really the same inbox) | One person can create several accounts with one mailbox. | A product or abuse problem. **Registry integrity is intact.** |
| **Over-normalizing** (treat two different mailboxes as the same) | A legitimate user is told their address is taken, and one user's registration can block another's. | A correctness and availability problem for real users. |

Because over-normalizing is the more harmful direction, the policy is conservative: apply universal rules only where they are always safe, and apply provider-specific rules only for providers whose behavior is documented and stable.

#### Safe, consistent normalization policy (v1)

| # | Rule | Rationale |
|---|---|---|
| 1 | Trim. Reject control characters, whitespace, more than 254 characters, or anything other than exactly one `@`. | Unambiguous parsing. No quoted local parts, so `@` cannot hide inside the local part. |
| 2 | **Domain:** lowercase, drop a trailing dot, convert to ASCII with IDNA (punycode), require a plain hostname with at least one dot. Reject on failure. | Canonical domain, no homograph variants, no IP literals. |
| 3 | **Local part:** lowercase. Allow only ASCII "dot-atom" characters, at most 64 characters. Reject non-ASCII local parts at launch. | Avoids look-alike and Unicode ambiguity. Trade-off: some legitimate internationalized addresses are rejected. |
| 4 | **Provider rules from a small, versioned allowlist.** Initially only `gmail.com` and its alias `googlemail.com`: drop everything from the first `+`, and remove dots. | Applied only where behavior is documented. |
| 5 | **All other domains:** no dot removal, no tag removal. | Never merge mailboxes we cannot prove are the same. |
| 6 | Reject if the local part is empty after normalization. | Prevents `+x@gmail.com` collapsing to an empty key. |
| 7 | Store the address **as submitted** (trimmed) in the account for sending mail. Use the normalized form **only** as the registry key. | Mail must go to the exact address the user typed. |
| 8 | **Version the policy** (for example `email-v1`) and record it. Changing rules requires a migration that checks for new collisions first. | A rule change can make two existing accounts collide. |

```js
import { domainToASCII } from "node:url";

const LOCAL_ATOM = /^[a-z0-9!#$%&'*+/=?^_`{|}~-]+(\.[a-z0-9!#$%&'*+/=?^_`{|}~-]+)*$/;
const HOSTNAME   = /^[a-z0-9]([a-z0-9-]*[a-z0-9])?(\.[a-z0-9]([a-z0-9-]*[a-z0-9])?)+$/;

const DOMAIN_ALIASES = { "googlemail.com": "gmail.com" };
const PROVIDER_RULES = { "gmail.com": { stripDots: true, stripPlusTag: true } };  // allowlist, versioned

export function normalizeEmail(raw) {
  const s = raw.trim();
  if (s.length > 254 || /[\s\u0000-\u001f]/.test(s)) return null;
  const at = s.lastIndexOf("@");
  if (at < 1 || s.indexOf("@") !== at) return null;            // exactly one "@", non-empty local part

  let local  = s.slice(0, at).toLowerCase();
  let domain = domainToASCII(s.slice(at + 1).replace(/\.$/, "").toLowerCase());   // IDNA to ASCII, "" on failure
  if (!domain || !HOSTNAME.test(domain)) return null;
  if (local.length > 64 || !LOCAL_ATOM.test(local)) return null;                  // ASCII dot-atom only

  domain = DOMAIN_ALIASES[domain] ?? domain;
  const rule = PROVIDER_RULES[domain];
  if (rule?.stripPlusTag) local = local.split("+")[0];
  if (rule?.stripDots)    local = local.replaceAll(".", "");
  if (!local) return null;

  return { normalized: `${local}@${domain}`, deliverTo: s };   // key from normalized, mail goes to deliverTo
}
```

The registry key is `SHA-256(normalized)` (Section 21 discusses a keyed hash as hardening). `domainToASCII` behavior must be tested against IDNA test vectors **[VERIFY]**.

**Caveats:** normalization rules must be versioned and stable. Stricter username rules exclude non-Latin usernames; supporting them needs a confusables policy (out of scope).

---

## 13. Redis Caching Strategy

### 13.1 Role

> Redis is a latency and cost optimization, not a correctness requirement. The system must remain correct if Redis is empty, down, or wrong.

Redis serves (a) availability hints and (b) rate-limit counters.

### 13.2 Cache-aside pattern

1. Look up `u:<normalized_username>`.
2. On a miss or Redis error, read the registry.
3. Store the answer with a TTL.

| Value | TTL (starting assumption) | Reason |
|---|---|---|
| `taken` | 1 hour | A taken name rarely becomes free, so staleness is cheap. |
| `free` | ~5 seconds, or do not cache | A free name can be claimed at any moment; a stale "free" misleads users. |

### 13.3 Invalidation

- After signup **commits**, set `taken` (best effort; never before the commit).
- After deletion, release, or reconciler abort, delete the key.
- Every key has a TTL, so a missed invalidation self-heals.
- **Order rule:** update the registry first, then the cache.

### 13.4 Stale data

| Situation | Result | Harm |
|---|---|---|
| Cache says free, name is taken | User submits, the conditional write fails, user sees "taken" | Poor UX only. **No duplicate.** |
| Cache says taken, name was released | Name looks unavailable until the TTL expires | Minor |

**Subtle cache race:** reader A reads "free" from the registry; B claims the name and caches `taken`; A then writes `free` over it. Mitigation: very short TTL for `free`, or do not cache `free`. Harm is limited to a few seconds of wrong hints.

### 13.5 Why Redis is not the source of truth

`SET NX` is atomic on one node, but:

| Risk | How a duplicate could occur |
|---|---|
| Async replication then failover | The primary accepts a claim and crashes before replicating; the promoted replica does not know it, so the name can be claimed again. |
| Persistence gaps | Some persistence modes can lose recent writes; with none, a restart loses everything. |
| Eviction | Memory pressure can evict a claim key. |
| Network partition | Cluster partitions can expose split primaries. |
| Memory cost | Holding 20 billion keys in RAM would be very large and expensive (roughly a terabyte or more, a rough estimate). |

### 13.6 Failure behavior

- **Redis down:** fall back to the registry, with rate limits and a circuit breaker so a flood of misses does not overload it.
- **Cache stampede:** add TTL jitter; optionally coalesce concurrent lookups for the same key.
- **Privacy:** cache email hints by hash only, never raw email.

---

## 14. Race Condition Handling

### 14.1 The broken pattern

```js
// BROKEN: a gap exists between the check and the insert
const existing = await db.findUsername(name);
if (existing) throw new Error("taken");
await db.insertUsername(name);
```

```
Time ->
A: check (free) ............ insert OK
B:        check (free) ............ insert OK     <- duplicate
```

No `try/catch` or `await` fixes this, because the gap is between two database calls.

### 14.2 The fix: one atomic conditional write

Check and write become one operation evaluated by the store. Section 15 shows the code.

### 14.3 What happens when two requests claim `rahul123` simultaneously

1. Both normalize to `rahul123`.
2. Both hash to the **same partition**, since routing depends only on the key.
3. The store serializes conditional writes on that item. One condition passes and its write is applied; the other fails.
4. The winner proceeds. The loser receives `409 USERNAME_TAKEN`.

Neither Redis nor application code takes part in that decision.

### 14.4 Duplicate requests from the same user: idempotency and the keyed fingerprint

A retry or double-click is different from two users competing. The idempotency layer must do three things:

1. Same key and same payload: return the same outcome, with no duplicate work.
2. Same key but a **different payload**: reject it, never silently return an unrelated result.
3. Never store the raw password.

#### The key

The client generates a random UUID (v4) per signup attempt and reuses it for retries of that attempt. The key is treated as unguessable (at least 122 bits of randomness). `accountId` is derived deterministically from the key, so every retry of one attempt targets the same account ID.

#### The fingerprint: HMAC, not a plain hash

To detect "same key, different payload", the service stores a fingerprint of the payload:

```
fingerprint = HMAC-SHA-256( secretKey, "signup-fp-v1|" || len(username):username || len(email):email || len(password):password )
```

- **Keyed (HMAC):** without the secret key the digest cannot be recomputed or checked, so it is not a guessable plain hash of the payload.
- **Length-prefixed fields** with a **domain-separation prefix:** prevents ambiguity (for example `("ab","c")` versus `("a","bc")`) and cross-use of the same key for another purpose.
- **Computed from the fields as submitted.** Retries of one attempt send identical bodies. Strictness is intended: a changed password counts as a different request.
- **Only the hex digest and a `fpKeyId` are stored.** The raw password is never written to the idempotency store, logs, or the response.
- **The secret key** lives in a secrets manager, not in the database or source control.
- **Comparison is constant-time**, using the stored `fpKeyId` to recompute.
- **Rotation:** new records use the new key id. Old keys remain available until the 24-hour record TTL has passed, so in-flight records can still be verified.

```js
import crypto from "node:crypto";

const FP_KEYS = { v1: Buffer.from(process.env.FP_KEY_V1, "base64") };   // from a secrets manager
const CURRENT_KEY_ID = "v1";

const field = (s) => { const b = Buffer.from(s, "utf8"); return Buffer.concat([Buffer.from(`${b.length}:`), b]); };

export function fingerprint({ username, email, password }, keyId = CURRENT_KEY_ID) {
  const msg = Buffer.concat([Buffer.from("signup-fp-v1|"), field(username), field(email), field(password)]);
  return { keyId, fp: crypto.createHmac("sha256", FP_KEYS[keyId]).update(msg).digest("hex") };
}

export function fingerprintMatches(stored /* { fp, fpKeyId } */, payload) {
  if (!FP_KEYS[stored.fpKeyId]) return false;                           // unknown key id: treat as mismatch
  const { fp } = fingerprint(payload, stored.fpKeyId);
  const a = Buffer.from(fp, "hex"), b = Buffer.from(stored.fp, "hex");
  return a.length === b.length && crypto.timingSafeEqual(a, b);
}
```

**Residual risk (stated honestly):** passwords have low entropy. If an attacker obtained **both** the HMAC secret key **and** the idempotency store, they could guess passwords offline against the stored digests, because HMAC is fast. Mitigations: keep the key in a separate secrets store with restricted access, keep records for only 24 hours, and rotate keys. **Alternative:** exclude the password from the fingerprint. That removes this risk, but a same-key retry with a different password would then silently return the first response. This design includes the password, because it also stops someone who learns a victim's key from reusing it with different credentials.

#### begin / complete / release

```js
export async function begin(key, payload) {
  const { keyId, fp } = fingerprint(payload);
  const now = Date.now();

  // 1. Try to create the record
  try {
    await ddb.send(new PutCommand({
      TableName: "idempotency",
      Item: { pk: key, fp, fpKeyId: keyId, status: "IN_PROGRESS",
              lockUntil: now + LOCK_MS, ttl: Math.floor(now / 1000) + TTL_S },
      ConditionExpression: "attribute_not_exists(pk)",
    }));
    return { state: "NEW" };
  } catch (e) { if (e.name !== "ConditionalCheckFailedException") throw e; }

  // 2. Record exists: read it (strongly consistent)
  const { Item } = await ddb.send(new GetCommand({ TableName: "idempotency", Key: { pk: key }, ConsistentRead: true }));
  if (!Item) return begin(key, payload);                       // expired between the two calls: try again

  // 3. Same key, different payload?
  if (!fingerprintMatches({ fp: Item.fp, fpKeyId: Item.fpKeyId }, payload))
    throw new AppError(422, "IDEMPOTENCY_KEY_REUSED", "Key already used with a different request");

  // 4. Already finished?
  if (Item.status === "COMPLETED") return { state: "DONE", response: Item.response };

  // 5. Still running?
  if (Item.lockUntil >= now)
    throw new AppError(409, "REQUEST_IN_PROGRESS", "Same request is still being processed");

  // 6. Lock expired (earlier attempt crashed): take over with a compare-and-swap on lockUntil
  try {
    await ddb.send(new UpdateCommand({
      TableName: "idempotency", Key: { pk: key },
      UpdateExpression: "SET lockUntil = :new",
      ConditionExpression: "#s = :ip AND lockUntil = :old",
      ExpressionAttributeNames: { "#s": "status" },
      ExpressionAttributeValues: { ":ip": "IN_PROGRESS", ":old": Item.lockUntil, ":new": now + LOCK_MS },
    }));
    return { state: "NEW" };
  } catch (e) {
    if (e.name === "ConditionalCheckFailedException")          // someone else took over first
      throw new AppError(409, "REQUEST_IN_PROGRESS", "Same request is still being processed");
    throw e;
  }
}

// Success or a final business answer (201, 409 taken): store it so retries replay it
export const complete = (key, status, body) => ddb.send(new UpdateCommand({
  TableName: "idempotency", Key: { pk: key },
  UpdateExpression: "SET #s = :c, response = :r",
  ExpressionAttributeNames: { "#s": "status" },
  ExpressionAttributeValues: { ":c": "COMPLETED", ":r": { status, body } },
}));

// Transient failure (503): do not make the client wait for the lock to expire
export const release = (key) => ddb.send(new UpdateCommand({
  TableName: "idempotency", Key: { pk: key },
  UpdateExpression: "SET lockUntil = :z",
  ConditionExpression: "#s = :ip",
  ExpressionAttributeNames: { "#s": "status" },
  ExpressionAttributeValues: { ":z": 0, ":ip": "IN_PROGRESS" },
}));
```

#### Retry handling

| Situation | Result |
|---|---|
| First request | Process |
| Same key, same payload, already completed | Return the stored response (same `201` and `accountId`), no new work |
| Same key, same payload, still running (double-click) | `409 REQUEST_IN_PROGRESS` with `Retry-After` |
| Same key, **different payload** | `422 IDEMPOTENCY_KEY_REUSED`. Fingerprints differ, and the stored result is never returned. |
| Earlier run crashed, lock expired | Retry takes over (compare-and-swap) and re-runs the steps, which are all idempotent (Section 20) |
| Earlier run hit a transient error (`503`) | Lock was released, so the retry proceeds immediately |
| Two retries race to take over an expired lock | Compare-and-swap lets exactly one proceed; the other gets `409` |
| Processing outlasts the lock | A second worker may run concurrently. This is safe: every step is idempotent for the same `accountId`, and both workers reach the same outcome. |

Final business answers are stored too: a stored `409` replays as `409` for that key, even if the name is later released. The client starts a new attempt with a new key.

Notes: the lock check uses an explicit `lockUntil`, so correctness does not depend on store-level TTL deletion, which in managed stores is typically delayed and best effort **[VERIFY]**.

### 14.5 Anti-patterns avoided

| Anti-pattern | Why it is wrong |
|---|---|
| Check-then-insert | Race window |
| Redis `SETNX` as the final claim | Failover, persistence gaps, or eviction can lose claims |
| Normalizing after insert | `Rahul` and `rahul` become different keys |
| In-process locks (`Map`, mutex) | Work in one Node process only; useless across many servers |
| Generic `500` on a unique violation | The user should see "taken" |
| Treating every cancelled transaction as "taken" | Conflicts and throttling are retryable, not business answers |
| Storing the raw password, or a plain hash of it, in the idempotency record | Leaks credentials or enables offline guessing |

### 14.6 Release policy (assumption)

When an account is deleted, its identifiers can be released. **Assumption:** the username release is delayed by a cool-down (for example 30 days, a policy choice, not a technical requirement) to reduce impersonation of a recently deleted account. Release is a **conditional delete** that succeeds only if the item still belongs to that `accountId`.

---

## 15. Atomic Operations and Unique Constraints

### 15.1 Concepts in this context

| Concept | Role here |
|---|---|
| **Unique constraint** | The database refuses duplicate keys. In SQL: `UNIQUE`. In the KV design: the identifier is the primary key, plus a conditional write. |
| **Atomic operation** | Check and write happen as one indivisible step, with no observable in-between state. |
| **Transaction** | Groups several writes so all succeed or none does. |
| **Idempotent condition** | `attribute_not_exists(pk) OR accountId = :a` lets the same account retry safely while rejecting a different account. |

### 15.2 SQL version (single-shard unique constraint)

```sql
CREATE TABLE users (
  id            BIGINT PRIMARY KEY,
  username_norm VARCHAR(30) NOT NULL,
  email_key     CHAR(64)    NOT NULL,
  UNIQUE (username_norm),
  UNIQUE (email_key)
);
```

```js
try {
  await pool.query(
    "INSERT INTO users (id, username_norm, email_key) VALUES ($1, $2, $3)",
    [id, usernameNorm, emailKey]
  );
} catch (err) {
  if (err.code === "23505") { /* unique_violation: report which constraint failed */ }
  else throw err;
}
```

This is sufficient only **within one database or one shard**. It cannot by itself enforce uniqueness across shards, which is why the key-based routing in Section 16 matters.

### 15.3 Conditional write for one identifier (KV store)

```js
const claimUpdate = (table, key, accountId, now) => ({
  Update: {
    TableName: table,
    Key: { pk: key },
    UpdateExpression:
      "SET accountId = :a, #s = if_not_exists(#s, :pending), createdAt = if_not_exists(createdAt, :now)",
    ConditionExpression: "attribute_not_exists(pk) OR accountId = :a",
    ExpressionAttributeNames: { "#s": "status" },
    ExpressionAttributeValues: { ":a": accountId, ":pending": "PENDING", ":now": now },
  },
});
```

- The condition makes the write succeed only if the key is **absent**, or **already owned by this `accountId`** (a retry).
- `if_not_exists(#s, :pending)` creates the claim as `PENDING` but **never downgrades** an already `ACTIVE` claim when a retry re-runs this step.
- `UpdateItem` creates the item if it does not exist, so this is both "insert if absent" and "re-assert if mine".

### 15.4 Step 1: the claim transaction

```js
await ddb.send(new TransactWriteCommand({
  TransactItems: [
    claimUpdate("usernames", usernameNorm, accountId, now),
    claimUpdate("emails",    emailKey,     accountId, now),
    { Put: { TableName: "claim_journal",
             Item: { pk: accountId, usernameKey: usernameNorm, emailKey, createdAt: now } } },
  ],
}));
```

```js
function classifyCancel(err) {
  const r = err.CancellationReasons ?? [];
  if (r[0]?.Code === "ConditionalCheckFailed") return "USERNAME_TAKEN";
  if (r[1]?.Code === "ConditionalCheckFailed") return "EMAIL_TAKEN";
  return "RETRYABLE";           // TransactionConflict, ThrottlingError, and similar are NOT business conflicts
}
```

Either **both claims and the journal entry are written, or nothing is**. A conflict on either identifier writes nothing, so a taken email never leaves the username claimed.

### 15.5 Step 3: the commit transaction

```js
const commitUpdate = (table, key, accountId) => ({
  Update: {
    TableName: table, Key: { pk: key },
    UpdateExpression: "SET #s = :active",
    ConditionExpression: "accountId = :a AND (#s = :pending OR #s = :active)",
    ExpressionAttributeNames: { "#s": "status" },
    ExpressionAttributeValues: { ":a": accountId, ":pending": "PENDING", ":active": "ACTIVE" },
  },
});

await ddb.send(new TransactWriteCommand({
  TransactItems: [
    commitUpdate("usernames", usernameNorm, accountId),
    commitUpdate("emails",    emailKey,     accountId),
  ],
}));
```

If either claim was deleted by the reconciler, the condition fails (a missing item cannot satisfy `accountId = :a`), nothing is written, and the signup returns `503`. This is the fencing mechanism explained in Section 20.4.

### 15.6 Transaction versus saga

| Option | How | Pros | Cons |
|---|---|---|---|
| **A. Store transaction (default)** | One transactional write claims both identifiers (plus the journal). All or nothing. | Simple reasoning; no half-claimed state from a business conflict | Higher cost and latency; size and throughput limits |
| B. Saga (fallback) | Claim username, then email; if email fails, delete the username (compensation). | Works when the store lacks cross-key transactions | A crash between steps leaves a stuck claim; needs reservations with expiry and cleanup |

**Decision:** Option A. Option B is the fallback. Note that in both options the **account creation is outside** the transaction when the Accounts DB is separate, so the lifecycle in Section 20 is needed either way.

### 15.7 Limitations of distributed transactions

Distributed (cross-partition) transactions are not free, and this design treats them as a tool of limited use:

1. **Cost and latency:** they coordinate several partitions (typically using a prepare/commit style protocol), so they cost more and take longer than single-item writes.
2. **Availability:** if any participating partition is unavailable, the transaction fails. More participants mean more failure modes.
3. **Contention:** transactions touching hot keys can conflict and be rejected or retried. The service must tell "retry" from "taken" (Section 15.4).
4. **Size and throughput limits:** managed stores cap items per transaction and may throttle transactional throughput **[VERIFY]**.
5. **They do not span databases.** The claim and commit transactions protect the registry only. Creating the account in a separate Accounts DB is a different operation that no transaction covers. Idempotency, the `PENDING` lifecycle, and the reconciler cover that gap.
6. **No cross-region atomicity.** A transaction is atomic in the region where it runs. It does not make a multi-active replicated table safe for uniqueness (Section 11.6).
7. **Scaling risk:** a design that put many keys per operation in one transaction would not scale. This design limits each signup to **two small transactions** (claim: 3 items, commit: 2 items), at a modest volume (~160/s peak assumption).

---

## 16. Database Sharding and Partitioning

### 16.1 Definitions

| Term | Meaning |
|---|---|
| Partitioning | Splitting data into parts |
| Sharding | Partitions placed on different machines |
| Horizontal scaling | Add more machines instead of making one bigger |

### 16.2 Why shard

Per Section 5, throughput is small. Sharding is justified by:

1. **Size and operations:** 2 to 6 TB on one node makes backup, restore, and failover slow and risky.
2. **Availability:** one machine failing affects only its share of keys.
3. **Growth:** capacity can be extended later.

### 16.3 Shard keys

| Registry | Shard key |
|---|---|
| Usernames | `hash(normalized_username)` |
| Emails | `hash(normalized_email)` (the SHA-256 key itself) |
| Accounts | `hash(account_id)` |
| Claim journal | `hash(account_id)` |

Hash sharding is used because alphabet ranges create hot spots (many names start with the same letters), and account-ID or time-based keys concentrate new writes on the newest shard. The cost: **no range queries**, which is a non-goal.

### 16.4 How global uniqueness holds across shards

This is the central correctness argument of the design:

1. Every normalized key maps **deterministically** to exactly one partition (`partition = f(hash(key))`).
2. At any moment, that partition has **one authoritative owner** for the key (a single leader or primary, with replicas for durability).
3. The conditional write for that key is evaluated **only by that owner**, serialized with other writes to the same key.
4. Therefore any two competing claims for the same key reach the **same arbiter**, and at most one can succeed.

So uniqueness across all shards reduces to *single-key, single-partition* atomicity. No cross-shard coordination is needed to decide a single identifier. Cross-shard coordination appears only for the **pair** (username shard + email shard), which is handled by the transaction in Section 15.4 and the recovery logic in Section 20.

This argument holds **only if**:

- normalization is identical on every service instance,
- routing is a pure function of the normalized key,
- a partition has exactly one writer at a time (including during resharding and failover),
- **for each key, exactly one region is authoritative for writes** (Section 11.6; multi-active replication breaks this), and
- claims are durable before the success response is returned.

If any of these is violated, uniqueness can break. They are the properties to test first.

### 16.5 Why not `hash(key) % N`

Changing N from 100 to 101 remaps almost every key, forcing a massive data migration. Section 17 shows the alternative.

### 16.6 Lookups across shards

Every lookup has its key, so it goes to **one** shard:

| Operation | Routing |
|---|---|
| Username check or claim | `hash(username)` to one shard |
| Email check or claim | `hash(email)` to one shard |
| Signup | Two registry shards (one per registry), coordinated by the transaction |
| Account by ID | Accounts DB by `account_id` |

There is **no scatter-gather** anywhere in the design. The reason for two registries: if both identifiers lived in one table sharded by username, detecting an email duplicate would require querying every shard.

### 16.7 Illustrative machine count (self-managed case only)

If self-managed with ~250 GB per shard as a comfortable operational size: 2 TB / 250 GB is about 8 shards, times 3 replicas is about 24 nodes, with headroom from extra logical partitions. This is an **illustration**, not a recommendation. With a managed store, sizing is the provider's responsibility.

### 16.8 Resharding

Add a node, copy selected partitions, switch routing, delete old copies. The dangerous moment is the switch: a partition must have **exactly one writer** at any time, or two copies could accept the same claim. Managed stores handle this internally. Self-managed resharding of a uniqueness registry is the riskiest operation in the system.

---

## 17. Consistent Hashing

### 17.1 Idea

Imagine a ring of positions from 0 to 2^32. Each shard occupies one or more positions. A key's hash lands on the ring, and the key belongs to the **first shard clockwise** from that point.

```mermaid
flowchart LR
    K["key rahul123<br/>hash = 40"] --> SB["Shard B<br/>position 60"]
    SA["Shard A<br/>position 20"] --- SB --- SC["Shard C<br/>position 90"]
```

### 17.2 Adding a shard

If Shard D joins at position 75, only keys with hashes between 60 and 75 move (from C to D). Roughly **1/N of keys move**, not all of them.

### 17.3 Virtual nodes

A physical shard takes many ring positions. This evens out load, and when a shard fails its load spreads over many others instead of one neighbor.

### 17.4 Practical alternative: fixed logical partitions

Use a fixed number of logical partitions (for example 4096) mapped to machines. Adding a machine moves whole partitions. This is often simpler to operate than a ring, and is the model this design assumes for a self-managed deployment.

### 17.5 In the managed-store case

The provider hashes the partition key and manages placement. The exact mechanism is provider-specific. This design relies only on: *routing is by key hash, and one key lives in one partition at a time.*

### 17.6 Trade-offs

| Benefit | Cost |
|---|---|
| Little data moves when nodes change | Routing metadata must be stored and kept consistent |
| Even load with virtual nodes | More complexity than `hash % N` |
| Failures spread across many shards | Rebalancing still needs a safe single-writer handover |

---

## 18. Horizontal Scalability

### 18.1 Application tier

Stateless services scale by adding instances behind the load balancer. Password hashing (Argon2) is intentionally CPU-expensive and is a likely cost driver of the signup tier.

### 18.2 Reads and writes

**Reads (checks):** Redis absorbs repeated checks. Misses go to **one** shard each. Registry reads scale with partitions and replicas.

**Writes (claims):** each signup performs two small registry transactions (claim: 3 items, commit: 2 items) plus account writes. Volume is low (~160/s peak assumption). If volume grows, write capacity grows with partition count. Account creation is sharded by `account_id`.

**What does not scale easily:** cross-partition transactions on a hot path. The design limits each signup to two small transactions.

### 18.3 Hot partitions and uneven traffic

| Cause | Mitigation |
|---|---|
| Popular names checked repeatedly | Cache `taken` with a long TTL; per-IP rate limits |
| Bot hammering a single name | Per-IP/device limits at the gateway |
| Unlucky hash distribution | Virtual nodes or more logical partitions |
| Traffic spikes (campaigns, launches) | Headroom, autoscaling of the stateless tier, load testing |

New signups do not create a write hot spot, because keys are hash-distributed. A single key can still be hot for reads, which is why `taken` hints are cached.

---

## 19. Consistency and Availability

| Path | Consistency | Reason |
|---|---|---|
| Claim and commit (registry conditional writes and transactions) | **Strong** | A duplicate is not tolerable |
| Registry read on cache miss | Strong where supported | Reduces misleading hints |
| Redis hints | **Eventual** | A stale hint is harmless because the claim decides |
| Idempotency store | Strong conditional writes and strongly consistent reads | Concurrent duplicate requests must be distinguished |
| Registry versus Accounts DB | **No atomicity** between them | Bridged by the `PENDING` to `ACTIVE` lifecycle and the reconciler (Section 20) |

**Under failure, correctness wins.** If the registry cannot confirm a claim (for example during a partition), the signup returns `503` rather than guessing. Availability checks may still be served from cache as hints. In CAP terms: claims favor consistency over availability during partitions, while hints favor availability.

---

## 20. Failure Handling and Recovery

### 20.1 The problem: two databases, no shared transaction

A signup changes two stores: the **registry** (claims) and the **Accounts DB** (the account). If they are separate databases, no transaction makes "claim both identifiers" and "create the account" atomic. A crash between them can leave claims with no account. The design handles this with a claim lifecycle, idempotent steps, a journal, and a reconciler.

**Claim lifecycle**

```mermaid
stateDiagram-v2
    [*] --> PENDING: Step 1 claim transaction
    PENDING --> ACTIVE: Step 3 commit transaction
    PENDING --> [*]: reconciler abort transaction when stale
    ACTIVE --> [*]: release on account deletion
```

**The seven steps (see Section 8)**

| Step | Action | Store |
|---|---|---|
| 1 | Claim username and email as `PENDING`, add journal entry (one transaction) | Registry + journal |
| 2 | Create account with status `PENDING` | Accounts DB |
| 3 | **Commit:** both claims `PENDING` to `ACTIVE` (one transaction). **The commit point.** | Registry |
| 4 | Activate account (`PENDING` to `ACTIVE`) | Accounts DB |
| 5 | Delete journal entry | Journal |
| 6 | Record `201` in the idempotency store | Idempotency |
| 7 | Update cache (best effort) | Redis |

Rules that make this safe:

- An account can log in only when its status is `ACTIVE`, and it becomes `ACTIVE` only **after** its claims are `ACTIVE`.
- Every step is idempotent for a given `accountId`: re-running it after a crash is harmless.
- The journal entry exists from Step 1 to Step 5, so any unfinished signup is findable.

### 20.2 Crash at each point

| Crash after | State left behind | Retry with the same Idempotency-Key | No retry |
|---|---|---|---|
| `begin()` only | Idempotency record `IN_PROGRESS`, nothing else | Lock expires, takeover, start at Step 1 | Record expires by TTL. Nothing to clean. |
| **Step 1 (claims taken, no account yet)** | Claims `PENDING`, journal entry | Re-runs Step 1 (idempotent, status preserved), continues at Step 2 | Reconciler **aborts**: after the grace period both claims and the journal entry are deleted, and the name is free again |
| Step 2 | Claims `PENDING`, account `PENDING`, journal | Step 1 and 2 are harmless repeats, continues at Step 3 | Reconciler aborts claims and journal, then deletes the `PENDING` account (best effort) |
| Step 3 (committed) | Claims `ACTIVE`, account `PENDING`, journal | Step 3 repeats harmlessly, continues at Step 4 | Reconciler **finalizes**: activates the account, deletes the journal entry |
| Step 4 | Claims `ACTIVE`, account `ACTIVE`, journal | Continues at Step 5 | Reconciler finalizes: deletes the journal entry |
| Step 5 | Fully committed, idempotency record `IN_PROGRESS` | Re-runs idempotent steps, records `201`, returns the same `accountId` | Nothing to clean. Record expires. |
| Step 6 | Idempotency `COMPLETED`, cache not updated | Returns the stored response | Cache refills on the next check |

The headline case: **crash after claiming username and email, before account creation.** If the user retries with the same key, the same `accountId` is used, the claim condition `OR accountId = :a` passes, and the signup completes. If the user never retries, the reconciler deletes the stale claims.

### 20.3 The reconciler

A background job that reads **journal entries older than a grace period** (a multiple of the idempotency lock time; the exact value is a tuning choice **[VERIFY]**), and for each:

```mermaid
flowchart TD
    A["Read stale journal entry"] --> B["Try ABORT transaction:<br/>delete username claim if PENDING and mine,<br/>delete email claim if PENDING and mine,<br/>delete journal entry"]
    B -->|succeeds| C["Signup never committed.<br/>Name is free. Best-effort delete of the PENDING account row"]
    B -->|conditions fail: claims are ACTIVE| D["Signup had committed.<br/>FINALIZE: activate account if still PENDING, delete journal entry"]
    B -->|conflict or throttling| E["Leave entry, retry on the next pass"]
```

```js
await ddb.send(new TransactWriteCommand({
  TransactItems: [
    { Delete: { TableName: "usernames", Key: { pk: j.usernameKey },
        ConditionExpression: "accountId = :a AND #s = :pending",
        ExpressionAttributeNames: { "#s": "status" },
        ExpressionAttributeValues: { ":a": j.pk, ":pending": "PENDING" } } },
    { Delete: { TableName: "emails", Key: { pk: j.emailKey },
        ConditionExpression: "accountId = :a AND #s = :pending",
        ExpressionAttributeNames: { "#s": "status" },
        ExpressionAttributeValues: { ":a": j.pk, ":pending": "PENDING" } } },
    { Delete: { TableName: "claim_journal", Key: { pk: j.pk },
        ConditionExpression: "attribute_exists(pk)" } },
  ],
}));
```

If claims are `ACTIVE` but the account row is missing, that is an anomaly (it should be impossible, because Step 2 precedes Step 3). The reconciler alerts and does **not** release the claims automatically.

### 20.4 Why this is safe without trusting clocks (fencing)

The danger: a signup is slow, not dead. The reconciler decides it is stale and releases its claims, then the slow signup wakes up and carries on.

The design avoids this by making **commit and abort conflict on the same items**:

- A claim can leave `PENDING` in only two ways: the **commit** transaction (Step 3) or the **abort** transaction (reconciler).
- Both are conditional on the **same claim items** and the store serializes them, so **exactly one wins**.
- If the abort wins, the slow signup's commit fails its condition (the claims no longer exist). It cannot resurrect them and returns `503`. A later retry restarts at Step 1.
- If the commit wins, the abort fails its condition (`status` is no longer `PENDING`). The reconciler then finalizes instead of deleting.

Consequences:

- **Correctness does not depend on the grace period, on clocks, or on process pauses.** A paused worker cannot cause a duplicate.
- The grace period only trades *how long an orphaned name stays blocked* against *how often slow but healthy signups are aborted*.
- A slow signup that created a `PENDING` account just before being aborted leaves a harmless `PENDING` account row. It can never log in. The service deletes it on a failed commit (best effort), and the offline integrity check (Section 22) removes any that remain.

### 20.5 Variant: account in the same store

If the Accounts data were also a DynamoDB table in the same region and account, the account item could be added to the **same** claim transaction. That removes the orphaned-claim window and most of this lifecycle. The design does not assume it because the Accounts DB may be a different technology chosen for other reasons, and transaction size and item limits must be checked **[VERIFY]**. It is the simplification to prefer if the two stores can share a transaction.

### 20.6 Other failure scenarios

| # | Failure | Effect | Handling |
|---|---|---|---|
| 1 | Redis down | No hints | Fall back to the registry; rate limit; circuit breaker. Correctness unaffected. |
| 2 | Redis returns stale "free" | User sees a false "available" | Claim fails with `409`; user picks another name. No duplicate. |
| 3 | Cache stampede | Burst of registry reads | TTL jitter, request coalescing, rate limits |
| 4 | Registry unavailable during claim | Cannot decide ownership | Release the lock, return `503`; client retries with the same key. Never grant without confirmation. |
| 5 | Transaction cancelled for conflict or throttling | Not a business answer | Classified as retryable (`503`), never reported as "taken" |
| 6 | Accounts DB unavailable at Step 2 or Step 4 | Claims `PENDING` (or `ACTIVE` with a `PENDING` account) | Release lock, `503`. Retry resumes. Otherwise reconciler aborts or finalizes. |
| 7 | Concurrent identical requests | Two workers on one key | Conditional create and compare-and-swap on the idempotency record; the loser gets `409 REQUEST_IN_PROGRESS`, or both converge safely |
| 8 | Same key, different payload | Misuse or bug | HMAC fingerprint mismatch gives `422 IDEMPOTENCY_KEY_REUSED` |
| 9 | Username free but email taken | Partial-claim risk | The claim transaction cancels as a whole; the username stays free |
| 10 | Same user starts a **new** attempt (new key) while their earlier `PENDING` claim exists | They see "taken" for their own name until the earlier attempt is aborted or committed | Known UX limitation, bounded by the grace period. A shorter grace period reduces it. |
| 11 | Hot or throttled partition | Errors on some keys | Backoff with jitter, caching, rate limiting, more partitions |
| 12 | Resharding in progress | Risk of two owners for a partition | Single-writer-per-partition rule; prefer provider-managed resharding |
| 13 | Region failure or multi-region writes | Depends on deployment | Home-region routing (Section 11.6). Full design is future work. |
| 14 | **Point-in-time restore of the registry** | Claims made after the restore point disappear, so names could be re-issued | Do not take traffic after a restore until registry and accounts are reconciled: every account must have an `ACTIVE` claim for its identifiers, and missing claims must be re-created or the accounts flagged |

---

## 21. Security Considerations

| Threat | Mitigation |
|---|---|
| **Email enumeration** via the availability endpoint | Strict rate limit (lower than the username limit); CAPTCHA or proof-of-work under suspicion; consider removing the email hint and relying on the signup response or an email-verification flow |
| Enumeration via `EMAIL_TAKEN` at signup | Known residual leak. A common mitigation is an identical "check your email" response plus a notice to the existing owner. **Not implemented here.** |
| **Squatting on unverified emails** | A claim proves only that nobody registered the normalized string first. It does **not** prove the registrant owns the mailbox, so someone could register another person's address. Production should verify the email before treating the claim as final, or release unverified claims after a timeout. Out of scope here (Section 2), but it is a real limitation. |
| Username scraping | Per-IP/device rate limits; cache `taken` |
| Look-alike (homoglyph) usernames | Strict character allowlist after NFKC |
| Reserved-name abuse | Reserved list in the normalizer |
| Raw emails in the registry | Registry stores only a hash of the normalized email |
| Email hash guessability | Emails have low entropy, so a plain SHA-256 can be reversed by dictionary guessing. **Hardening:** a keyed hash (HMAC-SHA-256 with a secret from a secrets manager). Trade-off: the key must be protected, and rotation requires re-hashing every entry. The reference code uses plain SHA-256. |
| Stored email address (PII) | The Accounts DB keeps the address as submitted for delivery. Encrypt at rest, restrict access, and never log it. |
| Idempotency fingerprint | Keyed HMAC (Section 14.4); the raw password is never stored; secret key kept in a secrets manager and rotated; records expire after 24 hours; constant-time comparison |
| Idempotency key abuse | Random UUIDs; a reused key with a different payload is rejected (`422`) |
| Password storage | Memory-hard hash (Argon2); password never appears in logs, idempotency records, or responses |
| Information leakage in errors | One error format; no stack traces or database errors in responses |
| Oversized or malformed bodies | 10 KB body limit; schema validation |
| Emails in URLs and logs | Email endpoint uses a POST body |
| Transport and storage | TLS at the gateway; provider-managed encryption at rest |

---

## 22. Monitoring and Observability

Every request carries an `X-Request-Id`, logged across services.

| Metric | Why |
|---|---|
| Availability-check latency (p50/p95/p99) and error rate | Compare against targets |
| Signup latency and success/conflict/error rates | Product health |
| Conflict rate (`409`) over time | Spikes can signal a bot or a bug |
| Cache hit ratio and Redis errors | Hint-layer health |
| Registry throttling and per-partition heat | Hot-partition detection |
| Transaction cancellation reasons (taken versus conflict versus throttling) | Separate business answers from infrastructure problems |
| Idempotency outcomes (replay, in-progress, **fingerprint mismatch**) | Retry behavior and client bugs |
| **Age of the oldest journal entry and journal size** | Signups stuck in flight |
| **Reconciler outcomes: aborted, finalized, anomalies** | Frequency of the crash window |
| **Commit failures after an abort** | Grace period may be too short or the service too slow |
| Rate-limit rejections by endpoint and source | Abuse detection |

**Example alerts (thresholds to be tuned):** elevated `503`s from the registry, sudden conflict spikes, journal age above a threshold, any reconciler anomaly ("claims `ACTIVE` but no account"), cache hit-ratio collapse, unusual email-endpoint volume.

**Offline integrity check:** periodically verify that every `ACTIVE` account has matching `ACTIVE` registry entries and vice versa, and remove stale `PENDING` accounts with no journal entry and no `ACTIVE` claims. Any other mismatch signals a bug.

---

## 23. Bottlenecks and Trade-offs

| Decision | Benefit | Cost |
|---|---|---|
| Two registries | Every lookup is single-shard | Two writes per signup; coordination needed |
| Transaction over saga | Simpler failure reasoning | Higher cost and latency; transaction limits |
| `PENDING` to `ACTIVE` lifecycle with a journal | Safe recovery when claims and accounts live in separate databases; fenced against slow signups | Extra writes per signup (journal, commit, activation) and more states to reason about |
| Separate Accounts DB | Independent technology and scaling | No atomicity with the registry |
| Hash sharding | Even load | No range queries |
| Managed KV store | Low operational burden | Lock-in; less control; cost |
| Redis hints | Fast, cheaper reads | Extra component, stale data, invalidation logic |
| Strong consistency for claims | No duplicates | Errors instead of availability during partitions |
| Short TTL for "free" | Fewer misleading hints | More registry reads |
| Reconciler | Recovers stuck names | Another moving part; grace-period tuning |
| HMAC fingerprint including the password | Detects payload changes under one key | Residual offline-guessing risk if the key and store both leak |
| Conservative email normalization | Never merges distinct mailboxes | Some people can register several aliases of one mailbox |

**Likely bottlenecks:** throttling on a hot key's partition; transaction throughput if signups spike far above assumptions; cache-miss storms if Redis fails; Argon2 CPU in the signup tier.

### Multi-region (not fully designed)

Multi-active replication does **not** preserve uniqueness (Section 11.6). The safe starting point is a **home region per key**: all claims for a key go to one region, accepting extra latency for remote users on the one-time claim, while hints are served from local replicas or caches. If a home region is unavailable, claims for its keys fail rather than risk duplicates. A detailed design is future work.

---

## 24. Alternative Approaches

| Alternative | Why not selected |
|---|---|
| Single large PostgreSQL/MySQL instance | Strong constraint semantics, but one failure domain with multi-TB operations; not suitable as the final design at 10 billion accounts. Reasonable at smaller scale. |
| SQL with manual sharding (Citus/Vitess) | Works and is the best cloud-neutral option, but we would operate resharding and failover ourselves. |
| MongoDB sharded | Viable. A unique index must include the shard key, and cross-shard transactions are costly. More configuration risk (write concern, shard key). |
| Cassandra | Excellent scale and availability, but default eventual consistency; uniqueness needs lightweight transactions, which are slower and prone to contention. Riskiest for strict uniqueness. |
| Redis as the source of truth | Fast, but durability and failover semantics can lose claims, and memory cost is very high. Rejected. |
| Multi-active global tables as the uniqueness authority | Each region can accept the same claim locally, then replication overwrites one. Rejected (Section 11.6). |
| Bloom or cuckoo filter in front of the store | Cheaply answers "definitely free" and could cut registry reads. It adds memory (on the order of ~12 GB for 10 billion keys at 1% false positives, a rough estimate), a plain Bloom filter cannot delete, and it needs rebuilds. At this load Redis plus a strongly consistent store already meets the targets, so it was **not adopted**. It remains an optimization if read cost dominates. |
| One table keyed by username with email as an attribute | Detecting email duplicates would require scanning every shard. Rejected in favor of two registries. |
| Saga as the default | Simpler store requirements, but more failure cases (stuck claims). Kept as a fallback. |
| Account item in the same transaction as the claims | Removes the orphaned-claim window, but only works if the Accounts data lives in the same transactional store. Preferred if possible (Section 20.5), not assumed. |
| Reconciler deciding by "does the account exist?" | Racy: the account can appear after the check, just before the claims are deleted. Replaced by the conditional abort/commit fencing (Section 20.4). |
| Apply Gmail-style dot and `+tag` stripping to every domain | Merges distinct mailboxes at providers where those characters matter. Rejected for a conservative allowlist (Section 12.3). |
| Exclude the password from the idempotency fingerprint | Avoids the offline-guessing risk but lets a same-key retry with a different password return the first response. Not chosen. |
| Global trie or in-memory index | Large memory footprint and a hard consistency story; not needed for exact-match lookups. |
| Pure cache approach (no durable registry) | No durability. Rejected. |

---

## 25. Final Architecture Summary

### 25.1 Summary

- **Stateless Node.js/Express services** validate and **normalize first**, then route by key.
- **Redis is only a hint layer.** It caches `taken` for a long time and `free` for seconds, plus rate-limit counters. The system is correct without it.
- **Two durable registries** (usernames and hashed emails), each sharded by a hash of its own key, enforce uniqueness with **atomic conditional writes**. Uniqueness comes from making the normalized identifier the primary key, not from any automatic feature of the store.
- **Global uniqueness at 10 billion accounts** follows from one property: every normalized key maps to exactly one partition **with exactly one authoritative writer**, and that partition's single-key conditional write is the sole arbiter (Section 16.4). No cross-shard agreement is needed to decide one identifier. Across regions this holds only with home-region routing (Section 11.6).
- A **claim transaction** takes the username and email pair as `PENDING`. A **commit transaction** makes them `ACTIVE`. Its limits are acknowledged (Section 15.7).
- The registry and the Accounts DB may be **separate databases**, so recovery does not rely on one transaction spanning both. It relies on the `PENDING`/`ACTIVE` lifecycle, a claim journal, idempotent steps, and a reconciler whose abort and the signup's commit are **fenced against each other** (Section 20.4).
- **Idempotency keys** with an **HMAC fingerprint** of the payload detect key reuse with a different body, without storing the raw password. A deterministic `accountId` makes retries safe at every step.
- **Email normalization is conservative**: universal rules for case and domain, provider rules only for an allowlist (Gmail), and no merging of mailboxes we cannot prove are identical.
- **Every lookup is keyed**, so each request touches one shard per registry. There is no scatter-gather.
- **Scaling** comes from partitioning by hash. Sharding is justified by size, availability, and growth, since raw throughput is modest.
- **Correctness over availability** for claims; availability for hints.

> Two simultaneous signups for the same normalized username reach the same partition. The conditional write is serialized there: one succeeds, the other receives a conditional-check failure and the user sees "taken". Availability checks never reserve names.

### 25.2 Limitations and honest caveats

- **Nothing is benchmarked.** All size, throughput, latency, and memory figures are assumptions or estimates derived from stated inputs.
- Code is a **reference sketch** and has not been run.
- Cost at 20 billion items is not estimated.
- Managed-store limits and behaviors (transaction size, cancellation reasons, partition throughput, TTL timing, consistency options, global-table behavior) must be confirmed against current provider documentation (Section 25.4).
- **No global uniqueness is claimed across multiple active regions.** Multi-region is not designed in detail (Sections 11.6 and 23).
- The recovery design adds states and writes. It is justified by the separate-database assumption. If registry and accounts can share a transaction, prefer the simpler variant (Section 20.5).
- A user's own earlier `PENDING` claim can briefly block their next attempt with a new key (Section 20.6, row 10).
- Email enumeration cannot be eliminated while the product shows "email already registered".
- Registering an email does not prove ownership of the mailbox (Section 21).
- Normalization rules are policy and are hard to change after launch. Gmail behavior must be re-verified over time.
- The username cool-down length is a product decision, not decided here.

### 25.3 What I would do with more time

1. Load-test the registry with a realistic key distribution and a hot-key scenario.
2. Prototype the signup flow and test it with **fault injection**: kill the process at each of the seven steps and confirm the state matches Section 20.2, including a paused (not dead) worker racing the reconciler.
3. Model costs for the registry, journal, Redis, and the idempotency store.
4. Design the home-region approach for multi-region and its failover.
5. Evaluate the keyed email hash and the idempotency HMAC key management.
6. Reconsider a Bloom or cuckoo filter if registry read cost becomes significant.
7. Add email verification and decide how unverified claims expire.

### 25.4 Assumptions to verify before relying on this design

| # | Assumption | Where used |
|---|---|---|
| 1 | Conditional writes on one DynamoDB item are atomic and serialized | 11.5, 16.4 |
| 2 | `TransactWriteItems` semantics, cancellation reason codes, and transaction item and size limits | 11.5, 15.4, 15.7 |
| 3 | Strongly consistent reads are available on base tables but not on global secondary indexes or other regions | 11.5, 12.2 |
| 4 | TTL deletion is delayed and best effort | 11.5, 14.4 |
| 5 | Default global-table behavior (multi-active, asynchronous, last-writer-wins) and any multi-region strong-consistency mode and its restrictions | 11.6 |
| 6 | Point-in-time restore drops later writes | 20.6 |
| 7 | Gmail ignores dots and `+tag` for `gmail.com`, and `googlemail.com` is an alias. Google-hosted custom domains do not follow the same rule. | 12.3 |
| 8 | `url.domainToASCII` behavior against IDNA test vectors | 12.3 |
| 9 | Claim journal volume stays small enough to scan, or needs time-bucketing | 12.2 |
| 10 | Reconciler grace period versus idempotency lock duration | 20.3 |
| 11 | HMAC secret key storage, access control, and rotation process | 14.4, 21 |
| 12 | Whether the Accounts DB can share a transaction with the registry | 20.5 |
| 13 | Capacity numbers in Section 5 (accounts per year, checks per signup, bytes per item, overhead factor) | 5 |

---

## Glossary

| Term | Meaning |
|---|---|
| **Normalization** | Converting input to a canonical form so equivalent inputs map to one key |
| **Conditional write** | A write that applies only if a stated condition holds, evaluated atomically with the write |
| **Atomic** | Happens fully or not at all, with no observable in-between state |
| **Race condition** | Outcome depends on the timing of concurrent operations |
| **Transaction** | A group of operations that succeed or fail together |
| **Saga** | A sequence of steps with compensating actions to undo earlier steps on failure |
| **Idempotency** | Repeating an operation has the same effect as doing it once |
| **Fingerprint** | A digest of a request payload, used to tell whether two requests are the same |
| **HMAC** | A hash that incorporates a secret key, so outputs cannot be reproduced or checked without the key |
| **Claim lifecycle** | A claim is `PENDING` after Step 1 and `ACTIVE` after the commit transaction |
| **Commit point** | The transaction that turns both claims `ACTIVE`. After it, the signup cannot be rolled back. |
| **Claim journal** | A small table listing in-flight signups, so unfinished ones can be found and repaired |
| **Orphaned claim** | A claim whose signup never reached the commit point (for example because the service crashed) |
| **Reconciler** | Background job that aborts stale `PENDING` claims or finalizes committed ones |
| **Fencing** | Making two competing actions conflict on the same item so exactly one wins, instead of trusting timers |
| **Home region** | The single region authoritative for writes to a given key |
| **Shard / partition** | A slice of the data, on its own machine (shard) or logical unit (partition) |
| **Consistent hashing** | Key placement scheme that moves little data when nodes are added or removed |
| **Virtual node** | One of many ring positions assigned to a physical shard to even out load |
| **Hot partition** | A partition receiving disproportionate traffic |
| **Cache-aside** | The application reads the cache first and fills it from the database on a miss |
| **Cache stampede** | Many requests hitting the database when a popular cache key expires |
| **Strong / eventual consistency** | Reads always reflect the latest write / reads may be briefly stale and converge later |
| **Subaddressing (plus-addressing)** | Provider feature where `name+tag@domain` is delivered to `name@domain`. Not universal. |
| **Enumeration** | Repeatedly using an endpoint to discover which identifiers exist |