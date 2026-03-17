# 3. Technology Stack Justification

This document explains every technology used in the project, why it was chosen, and why it is a better fit than the alternatives for this particular use case.

---

## Backend Technologies

### 1. Node.js (Runtime)

**What it is**: A JavaScript runtime built on Chrome's V8 engine that allows running JavaScript on the server side.

**Why I chose it**:
- **Unified language**: Using JavaScript on both frontend AND backend means I can share logic, data structures, and mental models across the entire stack. For a solo developer, this reduces context-switching overhead significantly.
- **Non-blocking I/O**: The VCS operations (reading/writing files, S3 uploads/downloads, database queries) are I/O-heavy. Node.js's event-driven, non-blocking architecture handles concurrent file operations and API requests efficiently without spawning threads.
- **Strong file system support**: Node.js has a mature `fs` module with both synchronous and asynchronous APIs. Since the VCS engine heavily relies on file system operations (creating directories, copying files, reading commit histories), Node.js is a natural fit.
- **npm ecosystem**: Libraries like `yargs` (CLI), `uuid` (commit IDs), `aws-sdk` (S3), and `mongoose` (MongoDB) are all production-grade and well-maintained.

**Why not Python/Django?**
Python would work for the web API part, but its file I/O handling is synchronous by default. I would need `asyncio` or threading for concurrent operations. Also, using Python on the backend and JavaScript on the frontend means maintaining two separate codebases with different paradigms.

**Why not Java/Spring Boot?**
Java would add significant boilerplate for what is fundamentally a CRUD app with file operations. Spring Boot's annotation-heavy approach is overkill for this scale. Node.js lets me prototype and iterate faster.

**Why not Go?**
Go would excel at the file system operations and concurrency, but the web framework ecosystem is less mature than Express. For a project that also needs templating, middleware, and rapid API development, Express provides more out-of-the-box convenience.

---

### 2. Express.js (Web Framework)

**What it is**: A minimal, unopinionated web framework for Node.js.

**Why I chose it**:
- **Middleware pattern**: Express's middleware chain is perfect for composing authentication, request parsing, error handling, and route-specific logic. My JWT auth middleware plugs in cleanly before route handlers.
- **Router modularity**: Express Router lets me organize routes into separate files (`user.router.js`, `repo.router.js`, `issue.router.js`, `vcs.router.js`) and mount them with different prefixes. This keeps the codebase organized as it grows.
- **Simplicity**: Express stays out of the way. There's no magic — every request flows through middleware in the order I define. This makes debugging straightforward.
- **Community and ecosystem**: Express is the most widely-used Node.js framework, so finding solutions to problems and integrating third-party middleware is easy.

**Why not Fastify?**
Fastify is faster in benchmarks, but Express has a larger ecosystem and more middleware options. For a project of this scale, the performance difference is negligible, and Express's simplicity and documentation are more valuable.

**Why not NestJS?**
NestJS adds TypeScript decorators, dependency injection, and opinionated architecture. That's useful for enterprise-scale applications, but for this project it would add unnecessary complexity. I wanted full control over the architecture without framework-imposed patterns.

**Why not Koa?**
Koa is more modern than Express but has a smaller ecosystem. Express's middleware compatibility and community resources made it the safer choice for a project with multiple integration points (MongoDB, S3, Socket.IO, JWT).

---

### 3. MongoDB + Mongoose (Database)

**What it is**: MongoDB is a NoSQL document database. Mongoose is an ODM (Object Document Mapper) that provides schema validation and query building for MongoDB.

**Why I chose MongoDB**:
- **Flexible schema**: Repositories can have varying numbers of content items, issues, and metadata. MongoDB's document model handles this naturally without needing complex JOIN operations or migration scripts for schema changes.
- **Embedded relationships**: The ability to store arrays of ObjectId references (e.g., `repositories: [ObjectId]` in the User model) maps directly to the data relationships in a VCS platform. Each user owns multiple repos, each repo has multiple issues.
- **MongoDB Atlas**: Free-tier cloud hosting means zero infrastructure setup. I connected to a managed MongoDB Atlas cluster without needing to install or configure a database server locally.
- **JSON-native**: Since the entire stack works with JSON (Node.js, Express, React), MongoDB's BSON format means no data transformation layer is needed. What goes into the database is essentially what comes out.

**Why I chose Mongoose on top of MongoDB**:
- **Schema enforcement**: While MongoDB is schemaless, Mongoose lets me define strict schemas with validations (`required`, `unique`, `enum`), default values, and custom methods. This catches data integrity issues at the application level.
- **Population**: Mongoose's `populate()` method makes querying across relationships elegant — I can fetch a repository and automatically resolve its `owner` and `issues` references in a single query.
- **Middleware hooks**: Mongoose supports pre/post hooks for operations like save, which is useful for data transformation.

**Why not PostgreSQL?**
PostgreSQL would work but adds complexity:
- Need an ORM (Sequelize/Prisma) or raw SQL
- Schema migrations for every change
- JOINs are more verbose than Mongoose's `populate()`
- For a project where the data model is still evolving, MongoDB's flexibility is more productive

**Why not MySQL?**
Same reasons as PostgreSQL. Additionally, MySQL's strict typing adds configuration overhead for a project where I'm iterating quickly on the schema.

**Why not Firebase/Firestore?**
Firebase would handle auth and real-time data but locks me into Google's ecosystem. I wanted full control over the database schema, queries, and hosting. Also, Firebase's pricing model becomes unpredictable at scale.

---

### 4. AWS S3 (Remote File Storage)

**What it is**: Amazon Simple Storage Service — an object storage service for storing and retrieving files.

**Why I chose it**:
- **Simulates remote repositories**: In a real VCS, `push` sends data to a remote server and `pull` retrieves it. S3 provides durable, scalable object storage that perfectly simulates this remote repository concept.
- **Key-based organization**: S3's key-value structure (`commits/<commitID>/<filename>`) maps naturally to the commit directory structure. No need for a separate file system or database for commit storage.
- **SDK support**: The `aws-sdk` npm package provides a clean API for upload (`putObject`), download (`getObject`), and listing (`listObjectsV2`) operations.
- **Industry standard**: Using S3 demonstrates familiarity with cloud infrastructure, which is relevant for any production-grade application.

**Why not Google Cloud Storage?**
GCS would work identically, but AWS has a larger market share and more interview relevance. The `aws-sdk` is also more widely documented.

**Why not a separate MongoDB collection for file storage?**
Storing binary files in MongoDB (via GridFS or binary fields) is possible but not idiomatic. S3 is purpose-built for file storage with better performance characteristics for large files and listing operations.

**Why not just local file storage?**
The VCS already uses local storage for the CLI mode. S3 is specifically for the "remote" concept — demonstrating that the architecture can handle distributed version control where push/pull operations transfer data between local and cloud storage.

---

### 5. JWT (JSON Web Tokens) — Authentication

**What it is**: A compact, URL-safe token format for representing claims between two parties.

**Why I chose it**:
- **Stateless authentication**: JWTs are self-contained — the token carries the user ID and expiration. The server doesn't need to store sessions in memory or a database, which simplifies scaling.
- **Frontend-friendly**: The token is stored in localStorage on the client and sent with every request via the `Authorization: Bearer` header. This works naturally with SPAs where the frontend and backend are separate services.
- **Standard practice**: JWT is the industry standard for API authentication in modern web applications. Using it demonstrates understanding of contemporary auth patterns.

**Why not session-based auth?**
Sessions require server-side storage (memory, Redis, or database). For a stateless API that serves a SPA, JWTs eliminate this dependency. Sessions also don't work well when the frontend and backend are on different domains without complex cookie configuration.

**Why not OAuth/OAuth2?**
OAuth is for delegating authentication to third-party providers (Google, GitHub). For a self-contained platform where users register directly, JWT-based email/password auth is simpler and sufficient.

---

### 6. bcryptjs (Password Hashing)

**What it is**: A library for hashing passwords using the bcrypt algorithm.

**Why I chose it**:
- **Adaptive hashing**: bcrypt uses salt rounds (I use 10) that make brute-force attacks computationally expensive. As hardware improves, the salt rounds can be increased.
- **Built-in salting**: Each password hash includes a unique salt, so identical passwords produce different hashes. This prevents rainbow table attacks.
- **`bcryptjs` over `bcrypt`**: The `bcryptjs` library is a pure JavaScript implementation — no native C++ compilation needed. This avoids build issues across different operating systems and CI environments.

**Why not SHA-256 or MD5?**
These are fast hashing algorithms designed for data integrity, not password storage. They're vulnerable to brute-force attacks because they can compute billions of hashes per second. bcrypt is intentionally slow, which is what you want for password hashing.

**Why not Argon2?**
Argon2 is technically superior (winner of the Password Hashing Competition), but bcrypt is more widely supported, has better library maturity in the Node.js ecosystem, and is still considered secure for production use.

---

### 7. Socket.IO (Real-time Communication)

**What it is**: A library for real-time, bidirectional event-based communication.

**Why I chose it**:
- **Future-proof architecture**: I integrated Socket.IO from the start to support real-time features like live collaboration, real-time notifications, and live commit updates. The infrastructure is in place with room-based joining.
- **Fallback transport**: Socket.IO automatically falls back from WebSocket to HTTP long-polling in environments where WebSockets aren't supported.
- **Room-based architecture**: The `joinRoom` event handler sets up the foundation for repository-specific channels where collaborators can receive real-time updates.

**Why not raw WebSockets?**
Raw WebSockets don't handle reconnection, fallback transports, or room-based broadcasting. Socket.IO provides these out of the box.

---

### 8. Yargs (CLI Framework)

**What it is**: A library for building command-line interfaces with argument parsing.

**Why I chose it**:
- **Subcommand support**: Yargs makes it easy to define multiple commands (`init`, `add`, `commit`, etc.) with their own arguments, descriptions, and handlers — exactly what a VCS CLI needs.
- **Built-in help generation**: Running `node index.js --help` automatically shows all available commands with descriptions.
- **Argument validation**: Yargs validates required arguments (e.g., `add <file>` requires a file path) and shows helpful error messages.

**Why not Commander.js?**
Commander is another popular CLI framework. I chose Yargs because its builder pattern for defining commands with positional arguments is more explicit and readable for a multi-command tool.

---

### 9. UUID (Commit IDs)

**What it is**: A library for generating RFC 4122 universally unique identifiers.

**Why I chose it**:
- **Guaranteed uniqueness**: UUIDs ensure that commit IDs are globally unique without needing a centralized counter or database sequence. This is critical for a distributed VCS where commits may be created offline and merged later.
- **No collision risk**: The probability of UUID collision is astronomically low (1 in 2^122), making it safe for any practical use case.

**Why not incremental IDs?**
Incremental IDs (1, 2, 3...) would require a centralized counter, which breaks in distributed scenarios. If two users commit offline and then push, incremental IDs would collide.

**Why not Git-style SHA hashes?**
SHA-1 (which Git uses) generates IDs based on file content. This is more complex to implement correctly and requires hashing the commit tree. UUIDs provide uniqueness without content-dependent hashing, which is simpler for this implementation.

---

## Frontend Technologies

### 10. React 18 (UI Library)

**What it is**: A JavaScript library for building user interfaces using a component-based architecture.

**Why I chose it**:
- **Component reusability**: The UI naturally decomposes into reusable components — Navbar, RepoCard, CommitItem, CommandCard — that can be composed to build complex pages.
- **State management**: React's `useState` and `useEffect` hooks handle the dynamic state needed for form inputs, API responses, loading states, and error handling throughout the app.
- **Context API**: Built-in context (used for `AuthContext`) provides global state management without needing Redux for a project of this scale.
- **Large ecosystem**: React has the largest ecosystem of tools, libraries, and community resources, which accelerates development.

**Why not Vue.js?**
Vue is simpler for beginners but has a smaller ecosystem. React's JSX syntax gives more flexibility for complex component logic (like the tabbed RepoDetail view), and React's market adoption makes it more interview-relevant.

**Why not Angular?**
Angular is a full framework with TypeScript, dependency injection, and opinionated architecture. For a project where I want full control over the architecture and minimal boilerplate, React's library approach is lighter and more flexible.

**Why not Svelte?**
Svelte compiles to vanilla JS and is technically faster, but its ecosystem is still maturing. Library availability, community resources, and hiring relevance favor React.

---

### 11. Vite (Build Tool)

**What it is**: A next-generation frontend build tool that uses ES modules for faster development.

**Why I chose it**:
- **Fast HMR**: Vite's Hot Module Replacement updates the browser instantly when I save a file, without full page reloads. This dramatically speeds up frontend development.
- **ES Module based**: Vite serves source files as native ES modules during development, avoiding the expensive bundling step that Webpack performs.
- **Simple configuration**: The `vite.config.js` is 6 lines. Webpack would require 50+ lines of configuration for the same setup.
- **Optimized production builds**: Vite uses Rollup under the hood for production builds, which produces smaller bundles than Webpack.

**Why not Create React App (CRA)?**
CRA is deprecated and was always slower than Vite due to Webpack. Vite is the recommended build tool for new React projects.

**Why not Webpack?**
Webpack requires extensive configuration (loaders, plugins, dev server setup). Vite works out of the box with React and is significantly faster during development.

---

### 12. React Router DOM v7 (Routing)

**What it is**: The standard routing library for React single-page applications.

**Why I chose it**:
- **Declarative routing**: Routes are defined as a configuration array using `useRoutes()`, making the routing structure clear and maintainable.
- **Authentication guards**: React Router's `Navigate` component enables clean redirect logic for protected routes.
- **URL parameters**: Dynamic routes like `/repo/:id` provide clean URL-based navigation to specific repository pages.

---

### 13. Axios (HTTP Client)

**What it is**: A promise-based HTTP client for the browser and Node.js.

**Why I chose it**:
- **Interceptors**: Axios interceptors let me attach the JWT token to every request and handle 401 errors globally — in one place, not in every API call.
- **Request/response transformation**: Axios automatically serializes request bodies to JSON and parses JSON responses.
- **Instance configuration**: Creating an Axios instance with a base URL means I define `http://localhost:3333` once, not in every API call.

**Why not Fetch API?**
The native `fetch` API lacks interceptors, automatic JSON transformation, and instance configuration. I would need to write wrapper functions for all of these, essentially rebuilding what Axios provides out of the box.

---

## Summary Table

| Technology | Category | Why This Over Alternatives |
|------------|----------|---------------------------|
| Node.js | Runtime | Unified JS stack, non-blocking I/O for file operations |
| Express.js | Web Framework | Middleware pattern, router modularity, simplicity |
| MongoDB | Database | Flexible schema, embedded references, Atlas free tier |
| Mongoose | ODM | Schema validation, populate(), hooks |
| AWS S3 | File Storage | Industry-standard object storage for remote commits |
| JWT | Authentication | Stateless, SPA-friendly, no server-side session storage |
| bcryptjs | Security | Adaptive hashing, built-in salting, pure JS (no native deps) |
| Socket.IO | Real-time | Room-based events, auto-reconnection, fallback transport |
| Yargs | CLI Framework | Subcommand support, argument validation, help generation |
| UUID | ID Generation | Guaranteed uniqueness without centralized counter |
| React 18 | UI Library | Component-based, hooks for state, Context API, largest ecosystem |
| Vite | Build Tool | Fast HMR, ES module-based dev, minimal config |
| React Router | Routing | Declarative routes, auth guards, URL parameters |
| Axios | HTTP Client | Interceptors, instance config, auto JSON handling |
