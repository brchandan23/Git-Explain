# 7. Possible Interview Questions — With Model Answers

This document covers common and advanced questions an interviewer may ask about ApnaGit VCS, organized by topic. Each question includes a concise model answer based on what you actually built.

---

## Section 1: Project Overview Questions

---

### Q1. Can you walk me through your ApnaGit VCS project in 2 minutes?

**Answer:**
"ApnaGit VCS is a full-stack GitHub clone I built from scratch. The idea was to understand how version control systems work internally. The project has two modes. First, a CLI tool — similar to how you use git in the terminal. You run `init` to initialize a repo, `add` to stage files, `commit` to take a snapshot, `push` to upload commits to AWS S3, `pull` to retrieve them, and `revert` to restore an earlier state. Second, a web application where users can register, create repositories, perform those same VCS operations through a browser, track commit history, manage issues, and view a profile with a contribution heatmap.

The backend is Node.js with Express and MongoDB. The frontend is React with Vite. I used AWS S3 for remote commit storage, JWT for authentication, and bcrypt for password security. The whole stack — every controller, every schema, every React component, every CSS line — I designed and built myself."

---

### Q2. What problem does this project solve? Why did you build it?

**Answer:**
"My goal was to demystify what happens under the hood in version control systems. GitHub is a black box to most developers — you run `git push` and something happens on the server, but you don't know what. By building my own, I had to answer every question concretely: How are commits stored? Why are commit IDs unique? What does 'staging' actually mean at the file system level? How do push and pull work with remote storage?

Beyond learning VCS internals, the project also covers full-stack application development — auth, CRUD APIs, relational data modeling in a document database, React state management, and cloud integration. It's a comprehensive project that touches every layer of a modern web application."

---

### Q3. How is this different from just wrapping Git commands?

**Answer:**
"I didn't use Git at all — I implemented the VCS mechanics from scratch using the Node.js file system API. Each `commit` generates a UUID, creates a directory, copies staged files into it, and writes a metadata file. `push` uploads these directories to AWS S3 using the AWS SDK. `pull` lists and downloads objects from S3. `revert` reads files from a specific commit directory and restores them.

The approach is simplified — I use snapshots instead of diffs, and UUIDs instead of SHA hashes — but the core concepts are the same as Git. It's an intentional tradeoff: simplicity in implementation to make the concepts clear."

---

## Section 2: Architecture Questions

---

### Q4. Describe your backend architecture.

**Answer:**
"The backend follows an MVC pattern. There are three layers: models, controllers, and routes.

**Models** — Three Mongoose schemas: User (username, email, hashed password, repo references), Repository (name, description, visibility, owner, issue references), and Issue (title, description, status, repo reference).

**Controllers** — Business logic separated by domain: userController (signup, login, profile CRUD), repoController (repo CRUD, visibility toggle), issueController (issue CRUD), and vcsController (init, add, commit, push, pull, revert, status, history via HTTP).

**Routes** — Express Router files per domain. All user/repo/issue routes are aggregated in main.router.js and mounted at `/`. VCS routes are in vcs.router.js mounted at `/vcs`.

**Entry point** (`index.js`) uses Yargs to handle both CLI commands and the `start` command that launches the Express server."

---

### Q5. Why did you use Yargs in the backend entry point?

**Answer:**
"The backend has a dual mode — it can act as a CLI tool OR a web server. I used Yargs to parse command-line arguments and route to the correct handler. `node index.js start` launches the Express server. `node index.js init` runs the init logic without starting a server. `node index.js add myfile.js` stages a file.

Yargs handles required argument definitions, type checking, and automatic help text generation. Running `node index.js --help` prints all available commands. Without Yargs, I'd need to manually parse `process.argv`, which is error-prone."

---

### Q6. How does your dual-mode VCS work — CLI vs HTTP?

**Answer:**
"The CLI controllers (`init.js`, `add.js`, `commit.js`, etc.) operate on the local file system relative to `process.cwd()`. They're designed for a developer running commands in their own project directory.

The HTTP controllers (`vcsController.js`) are designed for a web server that manages multiple repositories simultaneously. Instead of `process.cwd()`, they use server-side paths like `.apnaGit-repos/<repoId>/`. The file content comes from the HTTP request body, not from a local file path.

I kept these as two separate controllers because the fundamental assumptions are different. Trying to make one controller handle both modes would introduce complex conditional logic."

---

### Q7. How is data organized in the database? Describe the relationships.

**Answer:**
"I have three models with bidirectional references.

A **User** has an array of Repository ObjectIds. This makes it efficient to fetch all repos for a user with a single query.

A **Repository** has an `owner` field pointing to a User ObjectId, and an `issues` array of Issue ObjectIds. The compound unique index on `(name, owner)` enforces that a user can't have duplicate repo names, but different users can have repos with the same name.

An **Issue** has a `repository` field pointing to a Repository ObjectId.

When I fetch a repository, I use Mongoose's `populate()` to resolve the owner and issues in a single query. When I delete a repo, I manually cascade-delete the issues and remove the repo reference from the user's repositories array, since MongoDB doesn't have automatic foreign key cascades."

---

### Q8. Walk me through what happens when a user creates a repository.

**Answer:**
"On the frontend, the user fills out the Create Repo form and submits. The form calls `repoAPI.create()` which sends a POST to `/repo/create` with `{ name, description, visibility, owner: userId }`.

In the `creteRepository` controller:
1. Validate the owner user exists with `User.findById(owner)`
2. Check for duplicate repo name for this user with `Repository.findOne({ name, owner })`
3. Create the repo document with `new Repository({ name, description, visibility, owner })`
4. Push the new repo's ID into the user's `repositories` array with `User.findByIdAndUpdate(owner, { $push: { repositories: newRepo._id } })`
5. Return the new repo

After the repo is created, the frontend automatically calls `vcsAPI.init(repoId)` which sends a POST to `/vcs/init`. This creates the `.apnaGit-repos/<repoId>/` directory structure on the server.

Finally, the user is navigated to `/repo/<id>` where they see the new repo's detail page."

---

## Section 3: Authentication and Security Questions

---

### Q9. How does authentication work in your project?

**Answer:**
"I use JWT-based authentication. On signup, the user provides a username, email, and password. The password is hashed using bcrypt with 10 salt rounds before being stored in MongoDB. A JWT is generated using `jsonwebtoken.sign({ id: user._id }, JWT_SECRET_KEY, { expiresIn: '7d' })` and returned to the client.

On login, the user provides email and password. I query the user by email — and I have to explicitly include the password with `.select('+password')` because the Mongoose schema has `select: false` on the password field. Then I compare the provided password against the stored hash using `bcrypt.compare()`. If it matches, I return a new JWT.

The frontend stores the token in localStorage and attaches it to every request via an Axios request interceptor as `Authorization: Bearer <token>`. The backend's `authMiddleware` extracts and verifies this token on protected routes."

---

### Q10. Why did you store the token in localStorage rather than a cookie?

**Answer:**
"I chose localStorage because the frontend and backend run on different ports (different origins), which makes cookie sharing more complex — it requires specific `SameSite=None; Secure` cookie configuration and HTTPS.

For this project, localStorage is a practical tradeoff. The vulnerability is XSS — if an attacker injects JavaScript into the page, they can read localStorage. To mitigate this, I ensure no user-provided content is rendered as raw HTML.

For a production application with higher security requirements, I'd use `httpOnly` cookies which are inaccessible to JavaScript and prevent XSS-based token theft. I'm aware of this tradeoff and made the pragmatic choice for a learning project."

---

### Q11. What happens if the JWT token expires?

**Answer:**
"The Axios response interceptor catches 401 responses. When a 401 is received, it clears all auth data from localStorage (`token`, `userId`, `username`) and redirects the user to the login page using `window.location.href = '/auth'`. This triggers a full page navigation rather than a React Router redirect, which ensures all component state is cleared and no stale data lingers in memory."

---

### Q12. Why `select: false` on the password field?

**Answer:**
"By default, Mongoose includes all fields in query results. If I do `User.find()` or `User.findById()`, the password hash would be included unless I explicitly exclude it in every query. That's error-prone — I might forget in one place and accidentally expose hashes.

Setting `select: false` in the schema means the password is NEVER included in query results unless explicitly requested with `.select('+password')`. I only do that in the login controller where I need to compare the provided password. Additionally, I have a `toJSON` transform that deletes the password from the serialized object, providing a second layer of protection."

---

## Section 4: Database Questions

---

### Q13. Why did you choose MongoDB over a relational database like PostgreSQL?

**Answer:**
"Three main reasons. First, the schema is still evolving — being able to add fields to a repository or user without writing migration scripts makes iteration faster. Second, the array-based relationships (a user has an array of repository IDs) map naturally to MongoDB's document model. In a relational database, this would require a junction table. Third, MongoDB Atlas provides a free tier with no infrastructure setup, which is ideal for a developer project.

The tradeoff is that MongoDB doesn't support transactions across documents by default (though it does support multi-document transactions since version 4.0). My deletion cascade operations run multiple sequential operations, which isn't atomic. In a production system, I'd either use MongoDB transactions or consider PostgreSQL for stronger ACID guarantees."

---

### Q14. How does Mongoose `populate()` work? What's the N+1 problem and how does it relate?

**Answer:**
"Mongoose `populate()` takes an ObjectId reference field and automatically queries the referenced collection to replace the ID with the actual document. For example, `Repository.find().populate('owner')` first fetches all repositories, then queries the User collection for each unique owner ID.

The N+1 problem is relevant here. If I fetch 10 repositories, without optimization, Mongoose might make 1 query for repositories + up to 10 queries for owners — 11 total. Mongoose is smarter than this: it collects all unique owner IDs and makes a single `$in` query to fetch all referenced users at once. So it's actually 2 queries: one for repos, one for all owners.

In my project, I use populate in `getAllRepository` and `fetchRepositoryById` to resolve owner details and issue lists in a single roundtrip."

---

### Q15. Explain the compound unique index you implemented and why you need it.

**Answer:**
"In `repoModel.js` I have `RepositorySchema.index({ name: 1, owner: 1 }, { unique: true })`. This creates a compound index at the database level.

The business rule is: a user cannot create two repositories with the same name, but two different users can both have a repository named `myapp`. A simple `unique: true` on the name field would enforce global uniqueness — that would prevent any two users from having repos with the same name, which is wrong.

The compound index enforces uniqueness only within the combination of (name, owner). MongoDB also creates a B-tree index on this compound key, which makes queries like `findOne({ name, owner })` faster.

I also add an application-level check before insertion so I can return a user-friendly error message instead of the raw MongoDB duplicate key error."

---

## Section 5: VCS Implementation Questions

---

### Q16. How does your commit system work internally?

**Answer:**
"When `commit` is called with a message:
1. I generate a UUID using the `uuid` library — this is the commit ID
2. I create a directory at `.apnaGit/commits/<commitID>/`
3. I list all files in `.apnaGit/staging/`
4. I copy each staged file into the commit directory
5. I write a `commit.json` file in the commit directory containing `{ message, date: new Date().toISOString() }`
6. I clear the staging directory

This is a snapshot-based approach — each commit contains complete copies of all staged files. It's different from Git which stores diffs. The advantage is that reverting is trivial: just copy files from the commit directory back to working directory. The disadvantage is higher storage usage."

---

### Q17. Why did you use UUIDs for commit IDs instead of SHA hashes like Git?

**Answer:**
"Git uses SHA-1 hashes of the commit's content — the hash is derived from the actual file contents, tree metadata, and parent commit hash. This gives content-addressable storage where identical content always has the same hash.

I chose UUIDs for simplicity. Implementing a correct SHA-based content-addressable storage system would require: hashing file contents, building a Merkle tree of the commit, hashing the tree, and storing objects in a packfile. That's significantly more complex.

UUIDs are universally unique (probability of collision is approximately 1 in 2^122) and require no content processing. The tradeoff is that identical commits have different IDs, unlike Git where identical content always has the same hash. For a learning implementation, the simplicity of UUIDs is worth this tradeoff."

---

### Q18. How does your push/pull to S3 work?

**Answer:**
"**Push**: I read all commit directories under `.apnaGit/commits/`. For each commit directory, I list all files inside it. For each file, I upload it to S3 using `s3.upload({ Bucket: 'apnagits3', Key: 'commits/<commitDir>/<file>', Body: fileContent })`. The S3 key structure mirrors the local directory structure.

**Pull**: I call `s3.listObjectsV2({ Bucket: 'apnagits3', Prefix: 'commits/' })` to get all objects in the commits prefix. For each object returned, I call `s3.getObject()` to download the content, then write it to the corresponding local path under `.apnaGit/commits/`, creating directories as needed.

The key insight is that the S3 key structure (`commits/<id>/<file>`) exactly mirrors the local directory structure (`.apnaGit/commits/<id>/<file>`), which makes the push/pull mapping straightforward."

---

### Q19. How does revert work? Can you revert to any commit?

**Answer:**
"Yes, you can revert to any commit by ID. The revert operation reads all files from `.apnaGit/commits/<commitID>/` (excluding `commit.json`) and copies them to the parent working directory, overwriting current files.

This means after a revert, the working directory contains exactly the files that were committed with that commit ID. Because each commit is a complete snapshot of staged files (not a diff), reverting is always a straightforward file copy — there's no need to apply reverse patches or walk a commit chain.

The limitation is that only files that were in that specific commit at the time of staging are restored. If you had other files in the working directory that weren't staged for that commit, they're left unchanged."

---

## Section 6: Frontend Questions

---

### Q20. How does React Context work in your project and why did you use it?

**Answer:**
"I created an `AuthContext` using `React.createContext()`. The `AuthProvider` component wraps the entire app and holds the `currentUser` state (the userId from localStorage). It also provides a `setCurrentUser` setter. Any component in the tree can access these via the `useAuth()` hook which calls `useContext(AuthContext)`.

I used Context instead of prop-drilling because `currentUser` is needed by multiple components at different depths — Navbar (to show login/logout), Routes (for auth guards), Profile (to know whose data to fetch). Passing it through every component as props would be verbose and fragile.

I didn't use Redux because the auth state is simple — just a single userId string. Redux would add unnecessary boilerplate for this use case."

---

### Q21. How do you handle API calls and errors in the frontend?

**Answer:**
"I built a centralized API service (`services/api.js`) using Axios. I create an Axios instance with the base URL pointing to my backend, which means I define the host once, not in every call.

Request interceptor: Before every request, it reads the token from localStorage and adds `Authorization: Bearer <token>` to the headers.

Response interceptor: If any response returns 401, it automatically clears localStorage and redirects to `/auth`.

For individual errors in components, I use try/catch around API calls and store the error message in component state, which is then displayed in the UI. I also use toast notifications (custom CSS-based toasts) for operation-level feedback like 'Commit successful' or 'Push failed'.

This pattern means error handling and auth token logic are defined once, not in every API call."

---

### Q22. Explain how your route protection works.

**Answer:**
"In `Routes.jsx`, before rendering any routes, I check `localStorage.getItem('userId')`. If it's null and the user is not on `/auth` or `/signup`, I return `<Navigate to='/auth' replace />`. If userId exists and the user is on `/auth` or `/signup`, I return `<Navigate to='/' replace />`.

The `replace` prop in `<Navigate>` replaces the current history entry instead of pushing a new one. Without `replace`, if someone navigates directly to `/profile` without being logged in, the redirect pushes `/auth` onto the history stack. Then after login, pressing back would return them to the blocked page. With `replace`, the blocked URL is replaced by `/auth` in the history stack."

---

### Q23. Why did you use Vite instead of Create React App?

**Answer:**
"Two main reasons. Development speed and modernity. Vite uses native ES modules in the browser during development, which means it doesn't need to bundle the entire application on every change. HMR updates are near-instant because only the changed module is re-evaluated. Create React App uses Webpack under the hood, which bundles the entire app even for small changes — it gets slower as the app grows.

Also, CRA is officially deprecated. The React team now recommends framework-based approaches (Next.js) or build tools like Vite. Starting a new project with CRA in 2024 would be a poor choice."

---

## Section 7: Design Decisions and Scalability

---

### Q24. What would you change or improve if this were a production application?

**Answer:**
"Several things:

1. **Auth**: Move JWT tokens to `httpOnly` cookies instead of localStorage to prevent XSS-based theft.

2. **VCS storage**: Currently, VCS files live on the server's file system. In production with multiple servers, this breaks — a commit on server A is invisible to server B. I'd move VCS storage entirely to S3 with a proper key structure per user/repo.

3. **Database transactions**: The cascading delete operations (delete repo → delete issues → update user) run as separate operations. If one fails, the database is inconsistent. I'd use MongoDB multi-document transactions to make this atomic.

4. **Real-time updates**: Socket.IO is integrated but minimally used. I'd build room-based notifications so collaborators see real-time commit and issue updates.

5. **Actual diff-based commits**: Currently, each commit is a full file snapshot. For large files, this is storage-inefficient. I'd implement delta storage where only changed lines are stored, similar to how Git's packfiles work.

6. **Pagination**: `getAllRepository()` returns all repositories without limits. With thousands of repos this would be slow. I'd add cursor-based pagination.

7. **Environment-based config**: The frontend hardcodes `http://localhost:3333`. I'd use Vite's environment variables (`import.meta.env.VITE_API_URL`) to support different environments."

---

### Q25. How would you scale this application to support 100,000 users?

**Answer:**
"At 100k users I'd address several bottlenecks:

**Backend scaling**:
- Move to a horizontally scalable setup behind a load balancer. Since the backend is stateless (JWT auth), any server can handle any request.
- Socket.IO rooms need a shared adapter (Redis pub/sub) when running on multiple servers, otherwise room events don't propagate across instances.

**Database**:
- MongoDB Atlas auto-scales vertically, but I'd add read replicas for heavy read queries (getAllRepository, getCommitHistory).
- Add compound indexes for common query patterns.
- TTL indexes to automatically expire old data.

**VCS storage**:
- Migrate all VCS file storage from local file system to S3 with proper partitioning per user/repo. S3 scales infinitely.

**Frontend**:
- Serve the React bundle from a CDN (CloudFront) for global distribution.
- Implement code splitting — don't load the repo detail page code until the user navigates to a repo.

**Caching**:
- Add Redis for caching frequently accessed data (user profiles, repo lists).
- Cache-control headers for S3 assets."

---

### Q26. Why does your Socket.IO integration only have a `joinRoom` event? What's the plan?

**Answer:**
"The current implementation sets up the infrastructure — the Socket.IO server is initialized, attached to the HTTP server, and listening for `joinRoom` events. The client joins a room identified by the repository ID.

The reason it's not fully built out yet is that the core VCS and web platform features took priority. The groundwork is there: once a client joins a room, I can emit events like `commitCreated`, `issueUpdated`, or `collabNotification` to all clients in a repository's room.

The planned use cases are: real-time commit notifications when a collaborator pushes changes, live issue status updates, and potentially operational transformation for collaborative editing — though that last one is significantly more complex."

---

### Q27. What's the difference between your `authorizeMiddleware` (which you deleted) and `authMiddleware`?

**Answer:**
"The `authMiddleware` handles authentication — it verifies the JWT token and checks that the requester is a logged-in user. It answers 'Who are you?'

The `authorizeMiddleware` was intended to handle authorization — checking whether the authenticated user has permission to perform a specific action. For example, 'Only the repository owner can delete it.' It answers 'Are you allowed to do this?'

I deleted it when I refactored and decided to handle authorization checks inline in the controllers themselves (e.g., checking `repo.owner.toString() === req.user` before update/delete operations). In a larger application, I'd bring back a proper authorization middleware or use a role-based access control (RBAC) library."

---

## Section 8: Debugging and Problem-Solving Questions

---

### Q28. Tell me about a bug you fixed in this project.

**Answer:**
"The most significant bug was Mongoose's `populate()` returning `null` for the repository owner field. I had repositories in the database with valid ObjectId owner references, but when I fetched them with `populate('owner')`, the owner always came back as `null`.

I debugged it by: first checking the database directly in MongoDB Compass to confirm the owner IDs existed and were valid. They were. Then I checked whether the User model name matched the collection name where my users were stored. It didn't — I had originally created users with the native MongoDB driver, which stored them in a differently-named collection than what Mongoose expected.

The fix was to write a migration script that moved all users from the native collection into a Mongoose-managed collection, and updated all repository owner references to point to the new user IDs. I documented this entire process in the `Solved Errors/` folder because it's the type of subtle ORM issue that's hard to debug without methodical investigation — and future me (or a collaborator) would need that context."

---

### Q29. How did you debug the CORS issue?

**Answer:**
"I saw the exact error in the browser's network DevTools: `CORS policy: No 'Access-Control-Allow-Origin' header is present on the requested resource`.

Step 1: Added `app.use(cors())` to Express — fixed simple GET requests.

Step 2: POST requests with `Content-Type: application/json` still failed because they triggered a preflight `OPTIONS` request. CORS middleware was placed after some route definitions — moved it before all routes.

Step 3: Requests with the `Authorization` header failed with `Request header field Authorization is not allowed by Access-Control-Allow-Headers`. The default `cors()` configuration doesn't include the `Authorization` header in allowed headers. Fixed by specifying `cors({ origin: '*', allowedHeaders: ['Content-Type', 'Authorization'] })`.

The key debugging tool was the browser's DevTools Network tab — the preflight OPTIONS request clearly shows which headers or origins are being blocked."

---

### Q30. What would you add to this project if you had more time?

**Answer:**
"Several features that are architecturally blocked out but not implemented:

1. **Issue UI**: The `frontend/src/components/issue/` directory exists but is empty. I'd build a proper issue list, create, and detail view.

2. **Real contribution data**: The heatmap currently shows random data. I'd track actual commit activity in MongoDB (one record per commit with userId and timestamp) and aggregate it for the heatmap.

3. **Branching**: Currently the VCS is linear — one branch, one history. Git's power comes from branching. I'd add branch support by namespacing commits: instead of `commits/<id>/<file>`, use `branches/<branchName>/commits/<id>/<file>`.

4. **Diff viewer**: When viewing a commit, show which lines were added or removed using a diff algorithm (Myers diff or similar).

5. **Collaborators**: Add a `collaborators` array to the Repository model and implement permission checks so multiple users can push to the same repo.

6. **File browser**: Show the actual repository file tree based on the latest commit, similar to GitHub's file browser."

---

## Quick-Reference: Most Likely Questions by Category

| Category | Key Questions |
|----------|--------------|
| Project overview | Q1, Q2, Q3 |
| Backend architecture | Q4, Q5, Q6, Q7, Q8 |
| Auth & security | Q9, Q10, Q11, Q12 |
| Database design | Q13, Q14, Q15 |
| VCS implementation | Q16, Q17, Q18, Q19 |
| Frontend | Q20, Q21, Q22, Q23 |
| Design decisions | Q24, Q25, Q26, Q27 |
| Debugging | Q28, Q29, Q30 |
