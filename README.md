# Backend Ledger

> A ledger-based backend for account management and money transfers, built with **Node.js, Express, MongoDB, and Mongoose**.

Backend Ledger models financial activity as immutable debit and credit entries rather than treating a mutable account balance as the source of truth. It includes JWT-based authentication, account APIs, idempotency-aware transfers, MongoDB transaction sessions, and email notifications.

<p align="center">
  <strong>Ledger-first design · Transaction workflows · REST API · MongoDB</strong>
</p>

---

## Table of contents

- [Overview](#overview)
- [Why this project is interesting](#why-this-project-is-interesting)
- [Architecture](#architecture)
- [Transaction lifecycle](#transaction-lifecycle)
- [Data model](#data-model)
- [Tech stack](#tech-stack)
- [Getting started](#getting-started)
- [Environment variables](#environment-variables)
- [API reference](#api-reference)
- [Example requests](#example-requests)
- [Project structure](#project-structure)
- [Important implementation notes](#important-implementation-notes)
- [Roadmap](#roadmap)

## Overview

Backend Ledger is a REST API prototype for a simple account and transfer system.

Users can register and log in, create accounts, view their accounts and calculate balances. Authenticated users can initiate transfers between accounts. Each transfer is represented by a transaction record and corresponding **DEBIT** and **CREDIT** ledger entries.

The account balance is calculated from ledger history:

\[
\text{Balance} = \sum(\text{Credits}) - \sum(\text{Debits})
\]

This makes the ledger the balance source of truth and gives each balance a traceable history.

## Why this project is interesting

The project explores backend engineering concepts that matter in systems handling financial state:

- **Ledger-derived balances:** account balance is aggregated from credit and debit entries.
- **Immutable ledger entries:** schema-level immutability and update/delete middleware protect recorded entries from ordinary mutation operations.
- **Idempotency-aware transfers:** each transaction has a unique `idempotencyKey`; a previously completed request with the same key returns the existing transaction.
- **MongoDB sessions:** transfer writes are grouped in a database transaction.
- **JWT authentication:** protected routes accept a token from a cookie or an `Authorization` header.
- **System-user authorization:** initial-funds transfers use a separate middleware that checks the `systemUser` flag.
- **Email integration:** registration and transaction notification functions are implemented using Gmail OAuth2 through Nodemailer.

> This repository is a learning/prototype implementation, not a production-ready banking system. See [Important implementation notes](#important-implementation-notes) before using it with real funds or sensitive data.

## Architecture

The application follows a straightforward layered structure: routes delegate to controllers, controllers use Mongoose models, and supporting services handle email delivery.

```mermaid
flowchart TD
    Client["API Client"]
    Server["Express Application"]
    AuthRoutes["Auth Routes"]
    AccountRoutes["Account Routes"]
    TransactionRoutes["Transaction Routes"]
    AuthController["Auth Controller"]
    AccountController["Account Controller"]
    TransactionController["Transaction Controller"]
    Middleware["JWT / System User Middleware"]
    Models["Mongoose Models"]
    Mongo[("MongoDB")]
    Email["Email Service<br/>Nodemailer + Gmail OAuth2"]

    Client --> Server
    Server --> AuthRoutes
    Server --> AccountRoutes
    Server --> TransactionRoutes
    AuthRoutes --> AuthController
    AccountRoutes --> Middleware
    TransactionRoutes --> Middleware
    Middleware --> AuthController
    Middleware --> AccountController
    Middleware --> TransactionController
    AuthController --> Models
    AccountController --> Models
    TransactionController --> Models
    Models --> Mongo
    AuthController --> Email
    TransactionController --> Email
```

### Request authentication

```mermaid
flowchart TD
    A["Incoming protected request"] --> B{"Token in cookie<br/>or Authorization header?"}
    B -- No --> C["401 Unauthorized"]
    B -- Yes --> D["Check token blacklist"]
    D -- Blacklisted --> C
    D -- Not blacklisted --> E["Verify JWT signature"]
    E -- Invalid --> C
    E -- Valid --> F["Load user from database"]
    F --> G["Attach user to request"]
    G --> H["Run controller"]
```

The system-user middleware follows the same token checks and additionally verifies the user's `systemUser` property before allowing the initial-funds route.

## Transaction lifecycle

A normal transfer validates the supplied accounts, checks the idempotency key, checks account status, and derives the sender's available balance from ledger entries. It then writes a transaction and its two ledger entries within a MongoDB session.

```mermaid
sequenceDiagram
    autonumber
    actor Client
    participant API as Express API
    participant Auth as Auth Middleware
    participant DB as MongoDB
    participant Ledger as Ledger Model
    participant Mail as Email Service

    Client->>API: POST /api/transactions
    API->>Auth: Authenticate request
    Auth->>DB: Check blacklist and load user
    Auth-->>API: Authenticated user
    API->>DB: Validate source and destination accounts
    API->>DB: Look up idempotency key
    API->>Ledger: Aggregate sender balance
    Ledger->>DB: Read ledger entries
    DB-->>Ledger: Credits and debits
    Ledger-->>API: Derived balance
    Note over API,DB: If validation passes, begin MongoDB session
    API->>DB: Insert PENDING transaction
    API->>Ledger: Insert DEBIT entry
    API->>Ledger: Insert CREDIT entry
    API->>DB: Mark transaction COMPLETED
    API->>DB: Commit session
    API->>Mail: Send transfer notification
    API-->>Client: 201 transaction completed
```

### Transfer invariants represented in the code

For a successful transfer of amount `A`:

| Record | Account | Entry type | Amount |
|---|---|---|---:|
| Ledger entry 1 | Source account | `DEBIT` | `A` |
| Ledger entry 2 | Destination account | `CREDIT` | `A` |

The transaction model tracks `PENDING`, `COMPLETED`, `FAILED`, and `REVERSED` states. The current normal-transfer controller creates a pending transaction, writes both ledger entries, marks it completed, and commits the session.

### Idempotency behavior

The transaction controller checks whether the supplied idempotency key already exists:

```mermaid
flowchart TD
    A["Receive transfer request"] --> B["Find transaction by idempotencyKey"]
    B --> C{"Existing transaction?"}
    C -- No --> D["Continue transfer validation and processing"]
    C -- Yes --> E{"Existing status"}
    E -- COMPLETED --> F["Return existing transaction"]
    E -- PENDING --> G["Return processing response"]
    E -- FAILED --> H["Return retry/error response"]
    E -- REVERSED --> I["Return reversed/error response"]
```

The schema also creates a unique index for `idempotencyKey`. This is an important building block for preventing duplicate processing, though concurrency and retry behavior still need additional hardening for production.

## Data model

```mermaid
erDiagram
    USER ||--o{ ACCOUNT : owns
    ACCOUNT ||--o{ LEDGER_ENTRY : records
    TRANSACTION ||--|{ LEDGER_ENTRY : groups
    ACCOUNT ||--o{ TRANSACTION : sends
    ACCOUNT ||--o{ TRANSACTION : receives

    USER {
        ObjectId _id
        string name
        string email
        string password
        boolean systemUser
        date createdAt
        date updatedAt
    }

    ACCOUNT {
        ObjectId _id
        ObjectId user
        string status
        string currency
        date createdAt
        date updatedAt
    }

    TRANSACTION {
        ObjectId _id
        ObjectId fromAccount
        ObjectId toAccount
        number amount
        string status
        string idempotencyKey
        date createdAt
        date updatedAt
    }

    LEDGER_ENTRY {
        ObjectId _id
        ObjectId account
        ObjectId transaction
        number amount
        string type
    }
```

### Models at a glance

| Model | Responsibility |
|---|---|
| `User` | Stores user identity, password hash, and system-user flag |
| `Account` | Associates an account with a user; stores status and currency |
| `Transaction` | Records the sender, receiver, amount, status, and idempotency key |
| `Ledger` | Stores debit/credit entries associated with an account and transaction |
| `BlackList` | Stores logged-out JWTs; documents have a three-day TTL index |

### Balance calculation

The `Account.getBalance()` method uses a MongoDB aggregation pipeline to total credits and debits for an account and subtract debits from credits. An account with no ledger entries returns a balance of `0`.

```mermaid
flowchart LR
    A["Ledger entries for account"] --> B["Match account ID"]
    B --> C["Sum CREDIT amounts"]
    B --> D["Sum DEBIT amounts"]
    C --> E["Credits - Debits"]
    D --> E
    E --> F["Derived account balance"]
```

## Tech stack

| Technology | Role in this project |
|---|---|
| Node.js | JavaScript runtime |
| Express 5 | HTTP server and REST routing |
| MongoDB | Persistent document database |
| Mongoose | Schemas, models, aggregation, and sessions |
| JSON Web Token | Authentication tokens |
| bcryptjs | Password hashing and comparison |
| dotenv | Environment variable loading |
| cookie-parser | Reading and clearing authentication cookies |
| Nodemailer | Email notifications |
| Gmail OAuth2 | Email transport authentication |

## Getting started

### Prerequisites

- Node.js (use a version supported by the installed MongoDB driver)
- npm
- A MongoDB deployment that supports transactions (for example, a replica set or a suitable Atlas cluster)
- Gmail OAuth2 credentials if you want email delivery

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd backend-ledger
```

### 2. Install dependencies

The checked-in `package.json` currently lists only `dotenv`, `express`, and `mongoose`. The source code also imports `bcryptjs`, `jsonwebtoken`, `cookie-parser`, and `nodemailer`; install those runtime dependencies as well:

```bash
npm install
npm install bcryptjs jsonwebtoken cookie-parser nodemailer
```

The `dev` script invokes Nodemon through `npx`. If you want a locally installed development dependency, add it with:

```bash
npm install --save-dev nodemon
```

### 3. Configure environment variables

Create a `.env` file in the project root:

```env
MONGO_URI=
JWT_SECRET=

EMAIL_USER=
CLIENT_ID=
CLIENT_SECRET=
REFRESH_TOKEN=
```

See [Environment variables](#environment-variables) for details. Do not commit real credentials.

### 4. Start MongoDB

Set `MONGO_URI` to your MongoDB connection string. The normal transfer flow uses MongoDB sessions and transactions, so use a MongoDB deployment configured to support multi-document transactions.

### 5. Run the server

```bash
npm run dev
```

The current `server.js` listens on port `3000`.

Check the root route:

```bash
curl http://localhost:3000/
```

Expected response:

```text
Ledger Service is up and running
```

## Environment variables

| Variable | Required for | Description |
|---|---|---|
| `MONGO_URI` | Database | MongoDB connection string |
| `JWT_SECRET` | Authentication | Secret used to sign and verify JWTs |
| `EMAIL_USER` | Email | Gmail address used as the sender |
| `CLIENT_ID` | Email | Google OAuth2 client ID |
| `CLIENT_SECRET` | Email | Google OAuth2 client secret |
| `REFRESH_TOKEN` | Email | Google OAuth2 refresh token |

Email credentials are used by the Nodemailer service. The app's registration controller calls the registration email function after creating a user. Configure valid credentials if you want this flow to deliver mail.

## API reference

All routes are mounted from the Express application.

| Method | Endpoint | Access | Purpose |
|---|---|---|---|
| `GET` | `/` | Public | Health/status message |
| `POST` | `/api/auth/register` | Public | Register a user |
| `POST` | `/api/auth/login` | Public | Authenticate a user |
| `POST` | `/api/auth/logout` | Public route; token is read if present | Blacklist current token and clear cookie |
| `POST` | `/api/accounts` | Authenticated | Create an account for the current user |
| `GET` | `/api/accounts` | Authenticated | List current user's accounts |
| `GET` | `/api/accounts/balance/:accountId` | Authenticated | Get a derived account balance |
| `POST` | `/api/transactions` | Authenticated | Transfer funds between accounts |
| `POST` | `/api/transactions/system/initial-funds` | System user | Create an initial-funds transfer |

### Authentication

After login or registration, the API returns a JWT and sets a `token` cookie. Protected routes also accept:

```http
Authorization: Bearer <JWT>
```

### Request bodies

**Register — `POST /api/auth/register`**

```json
{
  "name": "Ada Lovelace",
  "email": "ada@example.com",
  "password": "replace-with-a-strong-password"
}
```

**Login — `POST /api/auth/login`**

```json
{
  "email": "ada@example.com",
  "password": "replace-with-a-strong-password"
}
```

**Create a transfer — `POST /api/transactions`**

```json
{
  "fromAccount": "SOURCE_ACCOUNT_OBJECT_ID",
  "toAccount": "DESTINATION_ACCOUNT_OBJECT_ID",
  "amount": 250,
  "idempotencyKey": "unique-client-generated-key"
}
```

**Create initial funds — `POST /api/transactions/system/initial-funds`**

```json
{
  "toAccount": "DESTINATION_ACCOUNT_OBJECT_ID",
  "amount": 1000,
  "idempotencyKey": "unique-initial-funds-key"
}
```

**Get balance — `GET /api/accounts/balance/:accountId`**

No request body is required.

> IDs in these examples are placeholders. Use actual MongoDB ObjectIds created by your running application. The API currently does not include a dedicated endpoint for creating a system user; that user must be provisioned separately.

## Project structure

```text
backend-ledger/
├── server.js
├── package.json
├── .env                      # local secrets; do not commit
├── .gitignore
└── src/
    ├── app.js
    ├── config/
    │   └── db.js
    ├── controllers/
    │   ├── account.controller.js
    │   ├── auth.controller.js
    │   └── transaction.controller.js
    ├── middleware/
    │   └── auth.middleware.js
    ├── models/
    │   ├── account.model.js
    │   ├── blackList.model.js
    │   ├── ledger.model.js
    │   ├── transaction.model.js
    │   └── user.model.js
    ├── routes/
    │   ├── account.routes.js
    │   ├── auth.routes.js
    │   └── transaction.routes.js
    └── services/
        └── email.service.js
```

## Important implementation notes

This section is intentionally transparent: it distinguishes what the current code implements from what should be improved before production use.

- **Account authorization:** the transfer controller looks up source and destination accounts by ID. It should additionally verify that the authenticated user owns the source account, and define the authorization policy for destination accounts.
- **Input validation:** validate that `amount` is a finite positive number, validate ObjectId formats, and validate request payloads consistently. The current required-field check does not reject every invalid numeric value.
- **Transaction cleanup:** use `try/catch/finally` around MongoDB sessions, abort the transaction on failure, and always end the session. The current normal-transfer controller returns from its catch path without explicit abort/session cleanup.
- **Concurrency-safe idempotency:** the unique index is useful, but a pre-check alone is not enough to handle simultaneous requests. Handle duplicate-key errors and define safe retry semantics.
- **Balance race conditions:** concurrent transfers can both read the same balance before either commits. Add an appropriate concurrency-control strategy and test it under load.
- **JWT cookie security:** configure cookie options such as `httpOnly`, `secure`, and `sameSite`, and use appropriate token expiration and rotation policies.
- **Password logging:** remove the `console.log` of the plaintext password in `comparePassword`.
- **Error handling:** add centralized Express error handling and avoid returning internal error details to clients.
- **Email reliability:** email delivery currently catches and logs errors. Consider an outbox/queue pattern so notification failure does not create ambiguity about a committed transfer.
- **Automated tests:** the repository currently has no test suite configured. Add unit and integration tests for authentication, authorization, balance calculations, duplicate requests, and transaction rollback.
- **Production configuration:** add request rate limiting, structured logging, security headers, CORS policy where needed, monitoring, and secret management.

## Roadmap

Potential next steps to evolve the project:

- [ ] Add automated unit and integration tests
- [ ] Add request validation and centralized error handling
- [ ] Enforce source-account ownership on transfers
- [ ] Harden transaction rollback and session cleanup
- [ ] Make idempotency safe under concurrent requests
- [ ] Add concurrency-safe balance checks
- [ ] Add secure cookie configuration and refresh-token strategy
- [ ] Add transaction history and account statement endpoints
- [ ] Add pagination and filtering for transaction history
- [ ] Add an email outbox or background job queue
- [ ] Add Docker configuration and CI workflow
- [ ] Publish an OpenAPI/Swagger specification

---

## Author

**Your Name**  
Aspiring Software Developer | Backend Engineering

- GitHub: <your-github-profile>
- LinkedIn: <your-linkedin-profile>
- Email: <your-contact-email>

If you find this project interesting, feel free to explore the code and share feedback.

---

<p align="center">
  <sub>Built to explore ledger-based accounting, API design, authentication, and transactional data workflows.</sub>
</p>
