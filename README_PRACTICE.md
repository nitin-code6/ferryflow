# FerryFlow: Technical Interview Preparation & Practice Guide
> **Role:** Candidate Interview Notes & Architecture Defense  
> **Target Level:** Fresher / Entry-Level Full-Stack Software Engineer  
> **Repository:** `nitin-code6/ferryflow`  
> **Status:** Part 1 & Part 2 (Overview & High-Level Design)

---

## Table of Contents
1. [PART 1: PROJECT OVERVIEW (The 2-Minute Pitch)](#part-1-project-overview-the-2-minute-pitch)
   - [1.1 Problem Statement & Target Audience](#11-problem-statement--target-audience)
   - [1.2 Spoken Interview Pitches (Scripted)](#12-spoken-interview-pitches-scripted)
   - [1.3 Tech Stack, Architectural Rationales & Alternatives](#13-tech-stack-architectural-rationales--alternatives)
   - [1.4 Engineering Contributions & Impressive Technical Highlights](#14-engineering-contributions--impressive-technical-highlights)
2. [PART 2: HIGH-LEVEL DESIGN (HLD)](#part-2-high-level-design-hld)
   - [2.1 Overall System Architecture & ASCII Diagram](#21-overall-system-architecture--ascii-diagram)
   - [2.2 Major Components & Inter-Service Communication](#22-major-components--inter-service-communication)
   - [2.3 End-to-End Data Flows (Sequence & Step-by-Step)](#23-end-to-end-data-flows-sequence--step-by-step)
   - [2.4 Design Trade-offs & Scalability Roadmap (10x to 100x)](#24-design-trade-offs--scalability-roadmap-10x-to-100x)
   - [2.5 Security, Error Handling & Deployment Setup](#25-security-error-handling--deployment-setup)

---

# PART 1: PROJECT OVERVIEW (The 2-Minute Pitch)

```
========================================================================================
QUICK SUMMARY
- Domain: Maritime Transit Logistics & Real-Time Passenger Ticketing
- Tech Stack: React 19, Node.js, Express 5, MongoDB, Redis, Socket.IO, Razorpay
- Core Innovations: Atomic Concurrency Lock, Redis-backed Dual JWT with Silent Refresh,
  Decoupled EventBus-to-WebSocket Sync, Dynamic Seat Matrix Generator
========================================================================================
```

---

### 1.1 Problem Statement & Target Audience

#### The Core Problem
Maritime passenger transport (ferries, coastal water taxis, island connectors) remains one of the most operationally fragmented transit sectors. Unlike commercial airlines or train networks:
1. **Lack of Live Information:** Ferry departures depend heavily on weather conditions, tides, and vessel maintenance. Passengers frequently arrive at harbor terminals only to find their ferry delayed or cancelled without prior notice.
2. **Counter Bottlenecks & Overbooking Risk:** Traditional harbors rely on physical ticket counters and manual paper manifests, causing long queues and dangerous seat-overbooking during peak tourist hours.
3. **Operational Silos:** Port managers manage fleets, route distances, departure timetables, and passenger complaints in separate spreadsheets or paper logs with zero real-time synchronization.

#### Who It Serves
* **Passengers (Citizens & Tourists):** Can query real-time routes, view an interactive cabin seat matrix, book tickets online, pay securely via Razorpay, and receive instant push updates if a ferry is delayed.
* **Harbor Operations Staff:** Can inspect passenger manifests, resolve passenger inquiries in real time, and monitor operational alerts without destructive edit permissions.
* **Harbor Administrators:** Have full command over fleet registration, dynamic route configuration, schedule orchestration, pricing, and system-wide broadcast alerts.

---

### 1.2 Spoken Interview Pitches (Scripted)

#### 30-Second Elevator Pitch (Word-for-Word)
> *"I built **FerryFlow**, a real-time maritime fleet operations and passenger ticketing platform built on the MERN stack with Redis and Socket.IO. It solves counter bottlenecks and passenger communication gaps in ferry transit by providing live schedule search, visual cabin seat selection with atomic race-condition prevention, and automated Razorpay checkout.*
>
> *On the backend, I designed a dual-JWT authentication system with Redis-backed refresh token rotation, an internal event-driven architecture using Node's EventBus to push live vessel updates to WebSocket rooms, and a dynamic cabin seat-layout generator based on vessel capacity."*

#### 2-Minute Detailed Pitch (Word-for-Word with Structured Beats)
> *"In many coastal and island regions, ferry transportation is critical, yet the operations remain largely analog—passengers wait in queues at harbor counters without live knowledge of delays, and operators struggle with manual manifests. I developed **FerryFlow** to digitize this end-to-end journey.*
>
> *Architecturally, the application is divided into three tiers: a modern React 19 single-page application styled with Tailwind CSS and DaisyUI, an Express.js REST API server, and a MongoDB Atlas database paired with a Redis in-memory cache.*
>
> *On the passenger side, users can search routes by origin, destination, and date. When selecting a ferry, my backend dynamically generates the deck and row seat matrix based on vessel capacity. To solve the concurrency problem of two passengers clicking and paying for the exact same seat simultaneously, I implemented a two-stage locking mechanism: a MongoDB compound partial unique index on active bookings, followed by an atomic `$findOneAndUpdate` query that verifies seat availability and decrements capacity in a single database operation.*
>
> *For real-time reliability, rather than tightly coupling my HTTP services to WebSockets, I implemented a decoupled EventBus architecture. When an admin updates a ferry status or a ticket is booked, an internal Node `EventEmitter` fires an event, which our Socket.IO server captures and broadcasts to dedicated schedule rooms.*
>
> *Security is reinforced with a dual-token JWT setup using `HttpOnly` cookies, silent token rotation backed by Redis, and an Axios response interceptor that queues failed requests during refresh cycles. Overall, FerryFlow combines transactional data integrity with low-latency real-time updates to make maritime transit as modern and seamless as commercial aviation."*

---

### 1.3 Tech Stack, Architectural Rationales & Alternatives

| Technology Layer | Chosen Tool | Concrete Reason for FerryFlow | Industry Alternative & Trade-off |
| :--- | :--- | :--- | :--- |
| **Frontend Framework** | **React 19** + **Vite 8** | Component reusability for deck layouts and real-time state sync. Vite provides instantaneous Hot Module Replacement (HMR) and optimized ES module bundling. | **Next.js**: Better for public SEO, but FerryFlow is an interactive SPA dashboard with private sessions where SSR introduces unnecessary server compute overhead. |
| **UI & Styling** | **Tailwind CSS v4** + **DaisyUI 5** | Utility-first styling enables rapid creation of nautical dark/light themes without CSS bloat. DaisyUI provides accessible UI components (modals, badges, drawers). | **Material UI (MUI)**: Heavy bundle size, harder to override default aesthetic styles. |
| **Backend Runtime** | **Node.js** + **Express.js 5** | Non-blocking, asynchronous I/O is ideal for high-concurrency ticket reservations and long-lived WebSocket connections on a single event loop. | **Java (Spring Boot) / Go**: Higher raw CPU throughput and type safety, but Node.js enables rapid full-stack JavaScript context sharing and unified Zod/JSON validation. |
| **Primary Database** | **MongoDB 9** (Mongoose) | Flexible document schema accommodates varying ferry deck configurations, nested passenger sub-documents, and polymorphic alert types. Supports multi-document ACID transactions. | **PostgreSQL**: Stronger relational constraints for financial ledgers, but MongoDB was chosen for rapid schema evolution and built-in atomic array updates (`$push`, `$pull`). |
| **In-Memory Cache** | **Redis 6** | Ultra-low-latency (<2ms) key-value storage for refresh token validation, access token blacklisting on logout, and session revocation. | **Memcached / In-Memory Node Maps**: In-memory maps don't persist across restarts and cannot be shared across multiple server processes. Memcached lacks data structures and TTL key-expiry triggers. |
| **Real-Time Protocol** | **Socket.IO 4.8** | Provides room-based multiplexing (`schedule:scheduleId`), automatic reconnection, and HTTP long-polling fallback for unreliable harbor network connections. | **Server-Sent Events (SSE)**: Unidirectional (server-to-client only); **Raw WebSockets**: Lacks built-in room management, heartbeat reconnects, and fallbacks. |
| **Payment Gateway** | **Razorpay** | Developer-friendly Indian market gateway with server-side HMAC-SHA256 signature verification and automated order receipt mapping. | **Stripe**: Superior international currency support, but Razorpay provides native Indian payment rails (UPI, RuPay, NetBanking) vital for local ferry transit. |
| **Email Service** | **Nodemailer 9** | Lightweight SMTP integration for sending transactional OTPs and HTML booking confirmation tickets. | **SendGrid / AWS SES**: Ideal for millions of marketing emails; Nodemailer SMTP is zero-cost and sufficient for transactional harbor notifications. |

---

### 1.4 Engineering Contributions & Impressive Technical Highlights

#### Your Concrete Deliverables
1. Designed the normalized database schema across 8 Mongoose models ([User](server/src/models/user.model.js), [Ferry](server/src/models/ferry.model.js), [Route](server/src/models/route.model.js), [Schedule](server/src/models/schedule.model.js), [Booking](server/src/models/booking.model.js), [Alert](server/src/models/alert.model.js), [Inquiry](server/src/models/inquiry.model.js), [Otp](server/src/models/otp.model.js)).
2. Implemented the core booking pipeline, handling seat conflicts, payment verification, and automated ticket generation.
3. Built the real-time event distribution layer connecting Express services to Socket.IO clients via an internal event bus.
4. Architected the dual-token auth lifecycle and client-side Axios silent refresh queue.

#### 4 Impressive Highlights to Emphasize in Interviews

1. **Two-Tier Race-Condition Defense:**
   * *Tier 1 (Database Index):* In `server/src/models/booking.model.js`, a compound unique partial index `{ schedule: 1, seatNumbers: 1 }` with `{ partialFilterExpression: { bookingStatus: { $ne: "cancelled" } } }` physically forbids duplicate seat records in MongoDB.
   * *Tier 2 (Atomic Update):* In `server/src/services/paymentService.js`, during payment confirmation, seats are locked using an atomic `Schedule.findOneAndUpdate`:
     ```javascript
     { _id: scheduleId, bookedSeats: { $nin: seatNumbers }, availableSeats: { $gte: seatsBooked } }
     ```
     This prevents dirty reads and phantom bookings without expensive table-level locks.

2. **Fault-Tolerant Redis Proxy Pattern:**
   * In `server/src/config/redis.js`, you wrapped the Redis client in a JavaScript `Proxy` (`safeClient`). If the cloud Redis instance suffers a momentary disconnect, rather than crashing the Express server on `client.get()` or `client.exists()`, the proxy gracefully catches the error, logs a warning, and returns a safe fallback (`false` or `null`).

3. **Decoupled Architecture via Singleton EventBus:**
   * In `server/src/utils/eventBus.js` and `server/src/config/socket.js`, the database services do not import the `io` instance directly. Instead, controllers/services emit local Node events (`eventBus.emit("seat:booked", ...)`), and the socket module listens and forwards them to specific rooms. This satisfies the **Single Responsibility Principle (SRP)** and makes backend services unit-testable in isolation without mocking WebSockets.

4. **Client-Side Request Queueing Interceptor:**
   * In `client/src/services/axios.js`, when an access token expires while multiple asynchronous components are querying the API, Axios catches the 401, buffers incoming requests into `failedQueue`, triggers a single `/auth/refresh-token` post, and then replays all queued promises seamlessly once the new cookie is set.

---
---

# PART 2: HIGH-LEVEL DESIGN (HLD)

```
========================================================================================
QUICK SUMMARY
- Architecture: Decoupled Multi-Tier Architecture with Pub/Sub Event Broadcasting
- Communication: HTTPS REST for State Mutations + WSS Socket.IO for Live Room Feeds
- Storage: MongoDB Atlas (Normalized, ACID Transactions) + Redis (Session/Blacklist)
- Security: HttpOnly Cookies, Dual JWT Rotation, RBAC Matrix, Security Headers
========================================================================================
```

---

### 2.1 Overall System Architecture & ASCII Diagram

FerryFlow is structured as a **Decoupled 3-Tier Web System** with an external Real-Time Event Pipeline and In-Memory Caching Layer:

```
+----------------------------------------------------------------------------------------------------+
|                                         CLIENT TIER                                                |
|                                                                                                    |
|   +--------------------------------------------------------------------------------------------+   |
|   |                       React 19 SPA (Hosted on Netlify / Port 5173)                         |   |
|   |                                                                                            |   |
|   |  [ Public Views ]       [ Passenger Portal ]        [ Admin & Staff Harbor Ops Portal ]     |   |
|   |  - Landing Page         - Schedule Search           - Fleet CRUD (Vessel capacities)       |   |
|   |  - Routes & Ferries     - Visual Seat Matrix        - Route & Schedule Orchestrator        |   |
|   |  - Auth (OTP/OAuth)     - Razorpay Modal Checkout   - Manifests & Broadcast Center         |   |
|   +--------------------------------------------------------------------------------------------+   |
|                 | (HTTP REST with Credentials)                         ^ (WSS Bi-directional)      |
|                 | (Axios Interceptor + Cookie Storage)                 | (Socket.IO Client)        |
+-----------------|------------------------------------------------------|---------------------------+
                  |                                                      |
                  v                                                      |
+------------------------------------------------------------------------|---------------------------+
|                                    API GATEWAY & BACKEND TIER          |                           |
|                                                                        |                           |
|   +--------------------------------------------------------------------|-----------------------+   |
|   |                      Express.js 5 Application (Hosted on Render)   |                       |   |
|   |                                                                    |                       |   |
|   |  [ Security & Middleware Pipeline ]                                |                       |   |
|   |  - Trust Proxy | CORS (Client URL) | Helmet Secure Headers         |                       |   |
|   |  - Rate Limiters (AuthLimiter / OtpLimiter)                        |                       |   |
|   |  - AuthMiddleware (Cookie JWT Check + Redis Blacklist)             |                       |   |
|   |  - RoleMiddleware (RBAC: Admin, Staff, Citizen, Tourist)           |                       |   |
|   |  - Zod Request Body Validation Pipeline                            |                       |   |
|   +--------------------------------------------------------------------|-----------------------+   |
|                 |                                                      |                           |
|                 v                                                      |                           |
|   +---------------------------------------+             +--------------------------------------+   |
|   |           Service Layer               |             |     Socket.IO Real-Time Server       |   |
|   |  - AuthService   - ScheduleService    |  Internal   |                                      |   |
|   |  - FerryService  - PaymentService     |  EventBus   |  Rooms:                              |   |
|   |  - BookingService- AlertService       | ----------> |  - `schedule:{id}` (Seat Sync)       |   |
|   +---------------------------------------+  (Node.js   |  - Global Broadcasts (Alerts/Status) |   |
|                 |               |           EventEmitter|  - Harbor Ops (Inquiry Status)       |   |
+-----------------|---------------|-----------------------+--------------------------------------+---+
                  |               |
                  v               v
+----------------------------------------------------------------------------------------------------+
|                                    DATA & EXTERNAL SERVICES TIER                                   |
|                                                                                                    |
|    +-----------------------------+   +----------------------------+   +------------------------+   |
|    |      MongoDB Atlas          |   |     Redis Cloud Cache      |   |   External 3rd-Party   |   |
|    |  (Primary Datastore)        |   |  (Session & Token Engine)  |   |   Integration APIs     |   |
|    |                             |   |                            |   |                        |   |
|    |  - Users (Credentials)      |   |  - `refresh:{userId}`      |   |  - Razorpay Orders &   |   |
|    |  - Ferries & Routes         |   |    (7-Day Session TTL)     |   |    HMAC Webhook Verify |   |
|    |  - Schedules (Seat Arrays)  |   |  - `blacklist:{token}`     |   |  - Google OAuth2 SDK   |   |
|    |  - Bookings & Transactions  |   |    (Remaining Access TTL)  |   |  - Nodemailer SMTP     |   |
|    |  - Alerts & Harbor Inquiries|   |  - Safe Proxy Wrapper      |   |    (Email Verification)|   |
|    +-----------------------------+   +----------------------------+   +------------------------+   |
+----------------------------------------------------------------------------------------------------+
```

---

### 2.2 Major Components & Inter-Service Communication

#### 1. Presentation Tier (React Frontend)
* **Responsibility:** Captures user actions, renders responsive interactive UI components (interactive seat charts, schedule filters, ticket cards), manages client-side authentication context via `client/src/context/AuthContext.jsx`, and handles route guards via `client/src/components/RoleProtectedRoute.jsx`.
* **Communication:** 
  * Initiates authenticated REST calls via `client/src/services/axios.js` transmitting `HttpOnly` cookie headers (`withCredentials: true`).
  * Establishes a persistent WebSocket channel via `client/src/services/socketService.js` to receive instantaneous push alerts without polling.

#### 2. API Routing & Middleware Layer (Express.js)
* **Responsibility:** In `server/src/app.js`, acts as the traffic controller:
  1. Configures proxy trust (`trust proxy: 1`) for cloud hosting (Render).
  2. Sets secure HTTP response headers (`X-Content-Type-Options`, `X-Frame-Options: DENY`, `HSTS`).
  3. Enforces rate limits (`server/src/middleware/rateLimiter/authLimiter.js`) to stop credential stuffing.
  4. Intercepts incoming requests with `server/src/middleware/auth.middleware.js` to verify JWT signatures and query Redis blacklist keys.
  5. Validates request payloads with Zod schemas (`server/src/middleware/validate.js`).

#### 3. Business Logic & Service Tier
* **Responsibility:** Encapsulates core domain business rules decoupled from HTTP transports.
  * `auth.service.js`: Handles registration transactions, password hashing via `bcrypt`, OTP validation with attempt throttling, and token issuing.
  * `schedule.service.js`: Cross-references route origin/destinations using case-insensitive regex, validates departure/arrival sequence chronologically, and ensures vessels are in `"available"` status.
  * `paymentService.js`: Generates Razorpay orders, executes atomic seat occupancy updates, confirms bookings, and dispatches confirmation emails.

#### 4. Decoupled Real-Time EventBus (`eventBus.js` & `socket.js`)
* **Responsibility:** Implements a publish-subscribe communication bridge.
  * When a booking succeeds, `paymentService.js` fires:
    ```javascript
    eventBus.emit("seat:booked", { scheduleId, seatNumbers });
    ```
  * `socket.js` handles this event and pushes it to clients scoped to that schedule:
    ```javascript
    io.to(`schedule:${scheduleId}`).emit("seat:booked", { scheduleId, seatNumbers });
    ```
  * *Why this matters:* Services remain pure and independent. You can test services without initializing WebSocket servers or mock sockets.

#### 5. In-Memory Caching & Session Engine (`redis.js`)
* **Responsibility:** 
  * Stores active refresh tokens under key `refresh:{userId}` with an exact 7-day TTL (`EX: 604800`).
  * Stores blacklisted access tokens upon logout under key `blacklist:{accessToken}` with a TTL equal to the token's remaining lifespan (`decoded.exp - now`).

---

### 2.3 End-to-End Data Flows (Sequence & Step-by-Step)

#### Use Case 1: Dual-Token User Authentication & Silent Renewal Flow
```
Passenger Browser                Express Server                Redis Cache               MongoDB
       |                               |                            |                       |
       |--- 1. POST /auth/login ------>|                            |                       |
       |    { email, password }        |--- 2. Find user & verify ->|---------------------->|
       |                               |<-- 3. User doc returned ---|<----------------------|
       |                               |--- 4. Verify bcrypt hash   |                       |
       |                               |--- 5. Generate tokens:     |                       |
       |                               |       Access (15 min)      |                       |
       |                               |       Refresh (7 days)     |                       |
       |                               |--- 6. SET refresh:{uid} -->|                       |
       |                               |       (TTL = 7 days)       |                       |
       |<-- 7. 200 OK + Set-Cookie ----|                            |                       |
       |    (accessToken, refreshToken)|                            |                       |
       |    (HttpOnly, Secure, SameSite)                            |                       |
     [ ... 15 Minutes Elapse - Access Token Expires ... ]           |                       |
       |                               |                            |                       |
       |--- 8. GET /api/v1/booking --->|                            |                       |
       |    (expired accessToken)      |--- 9. jwt.verify fails     |                       |
       |<-- 10. 401 Unauthorized ------|                            |                       |
       |                               |                            |                       |
 [ Axios Interceptor Catches 401: ]    |                            |                       |
 [ Queues pending requests into queue ]|                            |                       |
       |--- 11. POST /auth/refresh --->|                            |                       |
       |    (refreshToken cookie)      |--- 12. Check Redis session>|                       |
       |                               |<-- 13. Token matched ------|                       |
       |                               |--- 14. Rotate & SET new -->|                       |
       |<-- 15. 200 OK + New Cookies --|                            |                       |
 [ Axios Interceptor replays queued ]  |                            |                       |
 [ GET /api/v1/booking successfully ]->|                            |                       |
```

#### Use Case 2: Real-Time Conflict-Free Ferry Booking & Checkout
1. **Join Room:** When the passenger clicks on a schedule, `BookingPage.jsx` emits `socket.emit("join:schedule", scheduleId)`. Socket.IO places the socket into room `schedule:${scheduleId}`.
2. **Initial Reservation:** Passenger selects seats `["1A", "1B"]` and submits passenger details.
   * Client calls `POST /api/v1/booking` with `{ schedule, passengerDetails, seatsBooked: 2, seatNumbers: ["1A", "1B"] }`.
   * `booking.service.js` queries existing active bookings on that schedule.
   * If any seat in `["1A", "1B"]` is taken, returns `409 Conflict`.
   * Inserts a `Booking` document with `bookingStatus: "pending_payment"` and `paymentStatus: "pending"`.
   * If two users submit simultaneously, the MongoDB compound unique partial index `{ schedule: 1, seatNumbers: 1 }` throws duplicate key error `E11000`. The service catches it and returns a clean `409` message.
3. **Razorpay Order Creation:**
   * Client calls `POST /api/v1/payment/create-order` with `{ bookingId }`.
   * Backend verifies booking ownership and state, initializes order with Razorpay (`razorpay.orders.create({ amount, currency: "INR" })`), and stores `orderId` on the booking document.
4. **Checkout Execution:**
   * Frontend opens Razorpay Checkout modal. The passenger completes payment via UPI / Card.
5. **Atomic Verification & Real-Time Broadcast:**
   * Razorpay modal returns `razorpay_order_id`, `razorpay_payment_id`, and `razorpay_signature`.
   * Client posts payload to `POST /api/v1/payment/verify`.
   * Backend starts a Mongoose session transaction (`session.startTransaction()`).
   * Executes atomic capacity decrement & seat push on Schedule:
     ```javascript
     await Schedule.findOneAndUpdate(
       { _id: scheduleId, bookedSeats: { $nin: seatNumbers }, availableSeats: { $gte: seatsBooked } },
       { $push: { bookedSeats: { $each: seatNumbers } }, $inc: { availableSeats: -seatsBooked } },
       { session, new: true }
     );
     ```
   * Updates booking to `bookingStatus: "confirmed"`, `paymentStatus: "paid"`, and assigns ticket ID `FF-{timestamp}`.
   * Commits database transaction.
   * Triggers decoupled event: `eventBus.emit("seat:booked", { scheduleId, seatNumbers })`.
   * `socket.js` intercepts event and broadcasts to `io.to("schedule:${scheduleId}")`.
   * Every passenger currently viewing that ferry's seat grid immediately sees seats `"1A"` and `"1B"` switch from green (available) to red (locked) without refreshing their browser.
   * Asynchronously dispatches HTML ticket confirmation via Nodemailer.

---

### 2.4 Design Trade-offs & Scalability Roadmap (10x to 100x)

#### Key Architectural Trade-offs Made
1. **Monolith vs. Microservices:**
   * *Decision:* Monolithic modular architecture with clear service boundaries (`server/src/services`).
   * *Trade-off:* Microservices would provide isolated deployability for payments and schedules. However, for a maritime network with interdependent schedules, bookings, and vessels, microservices introduce distributed transaction overhead (Saga patterns, network latency, distributed tracing). A clean modular monolith guarantees atomic database transactions and instant development velocity.
2. **Stateful WebSockets vs. HTTP Short Polling:**
   * *Decision:* Socket.IO WebSocket channels.
   * *Trade-off:* WebSockets maintain open TCP connections, consuming server memory. However, HTTP short polling (e.g. asking every 3 seconds "is seat 1A booked?") would flood MongoDB with thousands of redundant read queries, burning database CPU and causing stale lock collisions.

#### How FerryFlow Scales

```
Scaling Milestones:
Current Baseline (1x): Single Node Server, Local/Atlas MongoDB, Redis Instance
10x Scale (10,000 DAU): Clustered Node + Socket.IO Redis Adapter + Distributed Rate Limiting
100x Scale (100,000+ DAU): Secondary Read Replicas + Route Cache + Asynchronous Worker Queues
```

##### Scaling to 10x Users (~10,000 Daily Active Passengers)
1. **Node.js Clustering & Load Balancing:**
   * Run Express instances behind an Nginx or AWS Application Load Balancer (ALB) across multiple CPU cores using PM2 or Docker containers.
2. **Socket.IO Redis Adapter:**
   * Currently, Socket.IO runs in server memory. When running multiple Node instances behind a load balancer, a passenger connected to Instance A wouldn't receive a seat-booking event emitted on Instance B.
   * *Fix:* Plug in `@socket.io/redis-adapter`. Redis Pub/Sub acts as the central message backplane synchronizing socket emissions across all server nodes.
3. **Distributed Rate Limiting:**
   * Swap out in-memory `express-rate-limit` with `rate-limit-redis`, pointing all limiters to Redis so rate counters are shared cluster-wide.

##### Scaling to 100x Users (~100,000+ Daily Active Passengers)
1. **MongoDB Read-Write Splitting:**
   * 90% of harbor traffic is read-heavy (passengers searching routes, checking arrival times). Configure Mongoose connection read preferences to query Secondary Replicas for `Schedule.find()` while routing ticket write operations strictly to the Primary Replica.
2. **Schedule & Route Cache Layer:**
   * Ferry routes and schedules rarely mutate mid-day. Cache schedule search responses in Redis under keys like `schedules:routeId:date` with a 60-second TTL. Invalidate cache on schedule updates via `eventBus.on("schedule:updated")`.
3. **Offloading Background Tasks to Message Queues (BullMQ / RabbitMQ):**
   * Currently, email dispatch via Nodemailer runs asynchronously within the HTTP request lifecycle. Under heavy load, SMTP socket handshakes can block Node's thread pool.
   * *Fix:* Push email and PDF generation jobs to a Redis-backed BullMQ worker queue handled by dedicated background worker processes.

---

### 2.5 Security, Error Handling & Deployment Setup

#### 1. Authentication & Authorization Security
* **Dual JWT Architecture:** Short-lived access token (15 mins) limits exposure window if stolen. Long-lived refresh token (7 days) rotated on every renewal.
* **XSS Attack Defense:** Both tokens stored strictly in `HttpOnly` cookies. JavaScript running in the browser cannot read `document.cookie`, neutralizing Cross-Site Scripting token theft.
* **CSRF Mitigation:** Cookies configured with `sameSite: "none"` (in cross-origin production with Netlify/Render) and `secure: true` (HTTPS only). Protected mutations require specific JSON payloads.
* **Token Invalidation on Logout:** Unlike naive JWT setups where tokens remain valid until expiration, FerryFlow's `server/src/services/auth.service.js` explicitly deletes `refresh:{userId}` from Redis and registers `blacklist:{accessToken}` with remaining expiration TTL.
* **Role-Based Access Control (RBAC):** Backend route guards (`server/src/middleware/role.middleware.js`) reject unauthorized roles with `403 Forbidden`. Frontend route guards (`client/src/components/RoleProtectedRoute.jsx`) enforce fine-grained capability checks (`client/src/config/permissions.js`).

#### 2. Standardized Error Handling Architecture
* Custom error wrapper `server/src/utils/ApiError.js` and standard response formatter `server/src/utils/ApiResponse.js`.
* Central Express error-handling middleware registered in `server/src/app.js`:
  ```javascript
  app.use((err, req, res, next) => {
      const statusCode = err.statusCode || 500;
      const message = err.message || "Internal Server Error";
      return res.status(statusCode).json({
          success: false,
          message,
          errors: err.errors || []
      });
  });
  ```
* Handled edge cases:
  * MongoDB `E11000` Duplicate Key (converted to user-friendly `409 Conflict`).
  * Zod validation failures (converted to structured `400 Bad Request` with field-level issues).
  * Expired or tampered JWTs (converted to `401 Unauthorized`).

#### 3. Production Deployment Topology
* **Frontend:** Hosted on **Netlify**, building from `client/` using Vite (`npm run build`), serving static optimized assets across Netlify's global CDN edge nodes.
* **Backend:** Hosted on **Render** web service, running `npm start` (`node src/server.js`) with HTTPS reverse proxy.
* **Database:** **MongoDB Atlas** Cloud M0/Dedicated Replica Set with automated daily snapshots and connection pooling.
* **Cache:** Cloud Redis instance with SSL/TLS socket connections.
