# interview-tdd-express-jest

> A Test-Driven Development (TDD) reference microservice implemented with Express.js, TypeScript, and Jest, demonstrating RESTful API route design, query filtering, and automated endpoint verification against an in-memory data store.

**Inception (First Commit):** `2025-03-19` • **Batch / Horizon:** `Batch 2024–2025` • **Architecture Domain:** `Test-Driven Development / REST Services`

---

## 📌 Architecture & Overview

`JobInterview_tdd-express-jest` is a lightweight Node.js/TypeScript REST API engineered as a technical interview assessment artifact. It showcases foundational Test-Driven Development (TDD) patterns using Express and Supertest to validate HTTP request lifecycles, query parameter parsing, and CRUD workflows against a fixture-backed in-memory entity store.

* **Context:** Technical interview live-coding assessment focused on building and testing a RESTful user management microservice following strict red-green-refactor TDD cycles.
* **Key Patterns:**
  * **Test-Driven Development (TDD):** Integration-level acceptance testing using Supertest to drive route implementation and status assertions.
  * **In-Memory Store:** Direct instantiation and mutation of an in-memory array initialized from a static JSON dataset (`data.json`).
  * **Custom Query String Parsing:** Configured custom query parser engine utilizing `qs` to handle nested and specialized query parameters.
  * **Single-File Monolithic Routing:** Colocation of application bootstrapping, middleware configuration, route handling, and execution control within `index.ts`.

### Project Structure

```
JobInterview_tdd-express-jest/
├── data.json           # Fixture dataset seeding the initial in-memory user array
├── index.ts            # Application root: Express server, route definitions, and mutation logic
├── index.spec.ts       # Jest/Supertest integration test suite
├── jest.config.ts      # Ts-jest configuration and testing environment options
├── package.json        # Dependencies, package manager settings (pnpm), and scripts
├── pnpm-lock.yaml      # Deterministic dependency lockfile
└── tsconfig.json       # TypeScript compiler options (ES2022 target, NodeNext resolution)
```

---

## 🛠 Tech Stack

* **Runtime & Framework:** Node.js (>= 20), Express `4.21.2`, TypeScript `5.8.2`
* **Transpilation & Execution:** `ts-node` `10.9.2`, `nodemon` `3.1.9`
* **Data & Serialization:** In-memory JSON store (`data.json`), `qs` `6.14.0` (query string parser)
* **Testing & Tooling:** Jest `29.7.0`, `ts-jest` `29.2.6`, Supertest `7.0.0`
* **Package Manager:** `pnpm` `10.6.4`
* **Typings:** `@types/express` `4.17.21`, `@types/jest` `29.5.14`, `@types/node` `20.17.24`, `@types/qs` `6.9.18`, `@types/supertest` `6.0.2`

---

## ✨ Features & Endpoints

* **Health Check & Ping:** Immediate root-level availability status check.
* **User Querying & Filtering:** Retrieval of full user records or prefix-filtered subsets matching the `name` field.
* **ID-Based Lookup:** Direct extraction of a single user by numeric identifier.
* **In-Memory Record Insertion:** Dynamic addition of user objects to the active runtime array.
* **Record Deletion:** Removal of existing entities from the memory pool by identifier.

### API Routes & Interface Specification

| Method | Route | Description | Expected Status | Query / Body Parameters |
|---|---|---|---|---|
| `GET` | `/` | Service health status | `200 OK` | None (`"Server Online"`) |
| `GET` | `/users` | List all users or filter by name prefix | `200 OK` | `starts_with` (string, case-insensitive) |
| `GET` | `/users/:id` | Fetch a single user by ID | `200 OK` | `:id` (numeric route parameter) |
| `POST` | `/users` | Append a new user to the in-memory array | `201 Created` | Request body with `User` payload |
| `DELETE` | `/users/:id` | Delete a user by ID | `204 No Content` | `:id` (numeric route parameter) |

#### Entity Schema

```typescript
type User = {
  id: number;
  name: string;
  surname: string;
  email: string;
};
```

---

## 🔍 Technical Audit & Known Limitations

> [!WARNING]
> This codebase was created in an interview setting and contains deliberate architectural simplifications and logical edge cases listed below.

* `[TECHNICAL DEBT]` **Array Underflow on `DELETE /users/:id`**: If an ID does not exist, `findIndex()` evaluates to `-1`. Invoking `users.splice(-1, 1)` strips the **last item** of the array rather than aborting, producing silent data corruption while incorrectly returning `204 No Content`.
* `[TECHNICAL DEBT]` **Missing Body Parser Middleware**: The Express instance does not mount `express.json()`. Outside mocked Supertest environments supplying synthetic payloads, incoming JSON request bodies on `POST /users` will resolve to `undefined`.
* `[TECHNICAL DEBT]` **Non-Standard Missing Resource Status**: `GET /users/:id` returns status `200 OK` with an empty payload when the user is not found, violating RFC 9110 HTTP semantics (`404 Not Found`).
* `[TECHNICAL DEBT]` **Global In-Memory Mutation & Test Pollution**: Mutating a global array without resetting state between test cases tightly couples tests to execution order in `index.spec.ts`.

---

## 🚀 Getting Started

### Prerequisites

* Node.js `>= 20.x`
* `pnpm` `>= 9.x` (or `npm` / `yarn`)

### Installation

```bash
# Clone the repository
git clone https://github.com/fabogit/interview-tdd-express-jest.git
cd interview-tdd-express-jest

# Install dependencies using pnpm
pnpm install
```

### Running the Application

```bash
# Development mode with auto-reload (nodemon + ts-node)
pnpm run start:dev

# Start standalone server via ts-node
pnpm start

# Typecheck and build production JavaScript output
pnpm run build
```

The server binds to port `3000` by default:
```bash
curl http://localhost:3000/
# Response: Server Online
```

### Running Tests

```bash
# Execute Jest test suite
pnpm test

# Run tests in watch mode
pnpm test -- --watch
```

---

## 📄 License & Author

Developed by [@fabogit](https://github.com/fabogit). Released under the [ISC License](package.json).
