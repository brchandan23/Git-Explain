# 2. End-to-End Development Process

This document describes how I built ApnaGit VCS step-by-step from scratch, covering every phase of development from initial planning to the final working system.

---

## Phase 1: Planning and Requirements Gathering

Before writing any code, I defined what the project needed to accomplish:

### Core Requirements
1. A version control system that mimics Git's fundamental operations (init, add, commit, push, pull, revert)
2. A web-based platform similar to GitHub where users can manage repositories through a browser
3. User authentication and authorization
4. Repository management with CRUD operations and visibility controls
5. Issue tracking system tied to repositories
6. A frontend that feels like GitHub — dark themed, responsive, professional

### Architecture Decisions Made During Planning
- **Backend-first approach**: I decided to build the VCS CLI logic first, then wrap it with HTTP endpoints, and finally build the frontend on top.
- **Monorepo structure**: Both `Backend/` and `frontend/` live in the same repository for easier development.
- **REST API design**: Chose REST over GraphQL for simplicity and because the data relationships are straightforward.
- **MongoDB over SQL**: The flexible schema of MongoDB suits a VCS where repository structures can vary.

---

## Phase 2: Building the Core VCS Engine (CLI Mode)

This was the first thing I built — the backbone of the entire project.

### Step 2.1: Repository Initialization (`init.js`)

I implemented the `init` command that creates the internal directory structure:

```
.apnaGit/
├── commits/        ← stores all commit snapshots
├── staging/        ← staging area for files to be committed
└── config.json     ← repository configuration
```

**How it works**: When a user runs `node index.js init`, the system creates a `.apnaGit/` folder in the current working directory (similar to how Git creates `.git/`). The `config.json` stores configuration like the S3 bucket name.

**Key decision**: I used `fs.mkdir` with `{recursive: true}` to handle nested directory creation in a single call, which avoids race conditions and simplifies error handling.

### Step 2.2: Staging Files (`add.js`)

The `add` command copies a specified file into the `.apnaGit/staging/` directory.

**How it works**: When you run `node index.js add myfile.txt`, the system copies `myfile.txt` into `.apnaGit/staging/myfile.txt`. This is analogous to `git add` — it moves files into a staging area before they can be committed.

**Key decision**: I used `fs.copyFile` instead of reading and writing the file content, which is more efficient and preserves file metadata.

### Step 2.3: Committing Changes (`commit.js`)

The `commit` command creates a snapshot of all staged files.

**How it works**:
1. Generate a UUID for the commit ID (using the `uuid` library)
2. Create a new directory: `.apnaGit/commits/<commitID>/`
3. Copy all files from `staging/` into this commit directory
4. Write a `commit.json` file with the commit message and timestamp
5. Clear the staging area

**Key decision**: Using UUIDs for commit IDs ensures global uniqueness without needing a central counter. This is important because when multiple users push to the same remote, commit IDs must not collide.

### Step 2.4: Pushing to Remote (`push.js`)

The `push` command uploads all local commits to AWS S3.

**How it works**:
1. Read all commit directories under `.apnaGit/commits/`
2. For each commit directory, read all files inside it
3. Upload each file to S3 under the key `commits/<commitID>/<filename>`

**Key decision**: I structured the S3 keys to mirror the local directory structure (`commits/<id>/<file>`), which makes pull operations straightforward — the S3 keys directly map to local paths.

### Step 2.5: Pulling from Remote (`pull.js`)

The `pull` command downloads commits from AWS S3 to the local machine.

**How it works**:
1. List all objects in the S3 bucket under the `commits/` prefix
2. For each object, download the file content
3. Write the file to the corresponding local path under `.apnaGit/commits/`

### Step 2.6: Reverting to a Previous Commit (`revert.js`)

The `revert` command restores the working directory to the state of a specific commit.

**How it works**:
1. Read all files in `.apnaGit/commits/<commitID>/`
2. Copy each file back to the parent (working) directory, overwriting current files

### Step 2.7: CLI Entry Point with Yargs (`index.js`)

I used the `yargs` library to build the CLI interface. Each command (`init`, `add`, `commit`, `push`, `pull`, `revert`) is registered as a yargs command with appropriate arguments and handlers.

```
node index.js init           → Initialize repository
node index.js add myfile.js  → Stage a file
node index.js commit "msg"   → Commit staged files
node index.js push           → Push to S3
node index.js pull           → Pull from S3
node index.js revert <id>    → Revert to commit
```

---

## Phase 3: Database Design and Models

After the CLI was working, I designed the MongoDB schemas for the web platform.

### Step 3.1: User Model (`userModel.js`)

```
User {
  username:      String (unique, required)
  email:         String (unique, required)
  password:      String (required, hidden from queries via select: false)
  repositories:  [ObjectId → Repository]
  followedUsers: [ObjectId → User]
  starRepos:     [ObjectId → Repository]
  timestamps:    createdAt, updatedAt
}
```

**Key decisions**:
- `password` has `select: false` so it's never accidentally returned in API responses
- `repositories` is an array of ObjectId references, creating a one-to-many relationship
- Added a custom `toJSON` method that strips the password field for extra safety

### Step 3.2: Repository Model (`repoModel.js`)

```
Repository {
  name:        String (required)
  description: String
  content:     [String]
  visibility:  Boolean (default: true = public)
  owner:       ObjectId → User (required)
  issues:      [ObjectId → Issue]
  timestamps:  createdAt, updatedAt
}
```

**Key decisions**:
- Compound unique index on `(name, owner)` — a user can't have two repos with the same name, but different users can
- `visibility` as a boolean for simplicity (true = public, false = private)
- `issues` array for bidirectional referencing with the Issue model

### Step 3.3: Issue Model (`issueModel.js`)

```
Issue {
  title:       String (required)
  description: String (required)
  status:      Enum ["open", "closed"] (default: "open")
  repository:  ObjectId → Repository (required)
  timestamps:  createdAt, updatedAt
}
```

---

## Phase 4: Building the REST API

### Step 4.1: User Controller (`userController.js`)

Implemented 6 endpoints:
- **POST /signup** — Hash password with bcrypt (salt rounds: 10), create user, return JWT token
- **POST /login** — Find user by email, compare bcrypt hashes, return JWT token
- **GET /allUsers** — Return all users
- **GET /userProfile/:id** — Return single user with populated repos
- **PATCH /updateProfile/:id** — Update email/password
- **DELETE /deleteProfile/:id** — Delete user and clean up

### Step 4.2: Repository Controller (`repoController.js`)

Implemented 8 endpoints:
- **POST /repo/create** — Validate owner exists, check for duplicate names, create repo, push repo ID to user's repositories array
- **GET /repo/all** — Return all repos with populated owner (username, email) and issues
- **GET /repo/:id** — Single repo with populated relationships
- **GET /repo/name/:name** — Regex-based search by repo name
- **GET /repo/user/:userID** — All repos owned by a specific user
- **PUT /repo/update/:id** — Update repo fields
- **DELETE /repo/delete/:id** — Delete repo, its issues, and the reference from the owner's user document
- **PATCH /repo/toggle/:id** — Toggle public/private visibility

### Step 4.3: Issue Controller (`issueController.js`)

Implemented 5 endpoints:
- **POST /issue/create/:id** — Create issue linked to a repo, push issue ID to repo's issues array
- **PUT /issue/update/:id** — Update title/description/status
- **DELETE /issue/delete/:id** — Delete issue and remove reference from repo
- **GET /issue/all/:id** — All issues for a repository
- **GET /issue/:id** — Single issue by ID

### Step 4.4: VCS HTTP Controller (`vcsController.js`)

This was a critical bridge between the CLI-based VCS and the web interface. I created HTTP versions of all VCS operations:
- **POST /vcs/init** — Initialize repo directory structure on the server
- **POST /vcs/add** — Accept file content via HTTP body and write to staging
- **POST /vcs/commit** — Create commit snapshot via HTTP
- **POST /vcs/push** — Mark commits as pushed (with push-log.json)
- **POST /vcs/pull** — Return commit history via HTTP
- **POST /vcs/revert** — Restore commit files to staging via HTTP
- **GET /vcs/status/:repoId** — Return repo initialization state, staged files, commit count
- **GET /vcs/history/:repoId** — Return sorted commit history

### Step 4.5: Authentication Middleware (`authMiddleware.js`)

Implemented JWT Bearer token verification:
1. Extract `Authorization` header
2. Verify it starts with `Bearer `
3. Decode the token using `jsonwebtoken.verify()` with the secret key
4. Attach `decoded.id` to `req.user` for downstream controllers

### Step 4.6: Route Organization

I organized routes using Express Router with a main aggregator pattern:
- `main.router.js` — Mounts user, repo, and issue routers
- `vcs.router.js` — Separate router for VCS endpoints under `/vcs/`
- Both mounted in `index.js` under `/` and `/vcs` respectively

---

## Phase 5: Building the Frontend

### Step 5.1: Project Setup

- Scaffolded the React app using Vite (`npm create vite@latest frontend -- --template react`)
- Installed dependencies: `react-router-dom` for routing, `axios` for HTTP requests
- Set up the folder structure:

```
src/
├── components/
│   ├── auth/       (Login, Signup)
│   ├── dashboard/  (Dashboard)
│   ├── repo/       (CreateRepo, RepoDetail)
│   ├── user/       (Profile, HeatMap)
│   └── issue/      (placeholder for future)
├── services/       (api.js — Axios client)
├── authContext.jsx  (React Context for auth state)
├── Routes.jsx      (Route definitions)
├── main.jsx        (Entry point)
└── index.css       (Global design system)
```

### Step 5.2: Design System (`index.css`)

I built a comprehensive 500+ line CSS design system from scratch, inspired by GitHub's dark theme:
- **CSS Custom Properties**: Defined a complete color palette, typography scale, spacing system, border radii, and shadows
- **Component Classes**: Buttons (primary, secondary, danger, ghost), inputs, cards, badges, toasts
- **Animations**: fadeIn, slideDown, pulse, shimmer for loading states
- **Responsive breakpoints**: Designed for desktop-first with mobile breakpoints
- **Custom scrollbar**: Styled to match the dark theme

### Step 5.3: Authentication System

**AuthContext (`authContext.jsx`)**: Created a React Context that provides the current user state (userId from localStorage) to the entire app via a `useAuth()` hook.

**Login Component**: Form with email and password fields, error display, loading state. On successful login, stores JWT token and userId in localStorage.

**Signup Component**: Form with username, email, password. Includes client-side validation (password minimum 6 characters). On success, stores credentials and navigates to dashboard.

**Route Protection (`Routes.jsx`)**: Implemented authentication guards — unauthenticated users are redirected to `/auth`, and authenticated users on `/auth` are redirected to `/`.

### Step 5.4: API Service Layer (`api.js`)

Built a centralized Axios client with:
- **Base URL configuration**: Points to `http://localhost:3333`
- **Request interceptor**: Automatically attaches the JWT Bearer token from localStorage to every request
- **Response interceptor**: Catches 401 errors, clears auth data, and redirects to login
- **Organized API modules**: `authAPI`, `userAPI`, `repoAPI`, `issueAPI`, `vcsAPI` — each with clearly named methods

### Step 5.5: Dashboard (`Dashboard.jsx`)

Built a three-column layout:
- **Left sidebar**: "Explore repositories" — displays up to 8 public repositories from all users
- **Center main area**: "Your Repositories" — lists the logged-in user's repos with search/filter, visibility badges, descriptions, and timestamps
- **Right sidebar**: "Quick Actions" — shortcuts to create a new repo or view profile
- **Empty state**: When no repos exist, shows a CTA to create the first repository

### Step 5.6: Repository Detail Page (`RepoDetail.jsx`)

This is the most complex component (400+ lines) with three tabbed sections:

1. **VCS Commands Tab**: A status bar showing initialization state, staged file count, and total commits. Six command cards for Init, Add, Commit, Push, Pull, and Revert — each with its own form inputs and action buttons.

2. **Commits Tab**: A timeline view of all commits showing message, truncated commit ID, date, file count, and a revert button per commit.

3. **Settings Tab**: Danger zone with repository deletion and confirmation dialog.

### Step 5.7: User Profile (`Profile.jsx` + `HeatMap.jsx`)

- Two-column layout with sidebar (avatar, username, email, stats, edit form) and main area (heatmap + repos)
- **HeatMap**: GitHub-style contribution graph with 365 cells, color-coded by activity level, with hover tooltips showing date and count

### Step 5.8: Navigation (`Navbar.jsx`)

- Sticky navbar with blur backdrop effect
- Conditional rendering based on auth state (logged in vs. not)
- ApnaGit branding with gradient text and GitHub octocat logo

---

## Phase 6: Integration and Testing

### Step 6.1: Connecting Frontend to Backend
- Configured CORS on the backend (`cors({origin: "*"})`)
- Tested every API endpoint through the frontend forms
- Debugged issues with Mongoose `populate()` returning null for owner references (documented in the `Solved Errors/` folder)

### Step 6.2: Database Migration
- When I switched from native MongoDB driver to Mongoose, existing user documents didn't match the new schema
- Wrote a migration script (`migrateUsers.js`) to transfer users from the old format to the new Mongoose-compatible format and update repository owner references

### Step 6.3: VCS Integration
- Connected the frontend VCS command cards to the HTTP VCS endpoints
- Implemented toast notifications for success/error feedback on each VCS operation
- Added status polling to show real-time repository state (initialized, staged files, commit count)

---

## Phase 7: Refinement and Polish

- Added loading states and disabled buttons during API calls
- Implemented error handling with user-friendly error messages
- Added responsive design breakpoints for tablet and mobile views
- Created the contribution heatmap for visual engagement on the profile page
- Polished the dark theme CSS with hover effects, transitions, and animations

---

## Development Timeline Summary

| Phase | What Was Built |
|-------|---------------|
| Phase 1 | Requirements, architecture planning |
| Phase 2 | Core VCS engine — init, add, commit, push, pull, revert (CLI) |
| Phase 3 | MongoDB schemas — User, Repository, Issue models |
| Phase 4 | REST API — Controllers, routes, middleware, HTTP VCS endpoints |
| Phase 5 | React frontend — Auth, Dashboard, Repo Detail, Profile, Design System |
| Phase 6 | Integration — CORS, populate fixes, migration script, VCS integration |
| Phase 7 | Polish — Loading states, error handling, responsive design, animations |
