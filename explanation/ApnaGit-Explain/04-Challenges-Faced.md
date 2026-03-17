# 4. Challenges Faced During Development

This document lists realistic technical problems and obstacles I encountered while building ApnaGit VCS. These are actual development challenges that arise when building a full-stack version control system from scratch.

---

## Challenge 1: Mongoose `populate()` Returning Null for Owner Field

### The Problem
After creating repositories through the API, when I fetched all repositories with `populate("owner")`, the `owner` field came back as `null` even though the owner ID was correctly stored in the database.

### Why It Happened
I initially stored users using the native MongoDB driver (`MongoClient`) before switching to Mongoose. The native driver created documents in a different collection format than what Mongoose expected. Mongoose's `populate()` looks for documents in the collection defined by the `ref` model name, but the old user documents were stored in a collection with a different naming convention.

Additionally, the ObjectId references stored from the native driver weren't recognized by Mongoose's population mechanism because they were stored as plain strings rather than proper Mongoose ObjectId types.

### Evidence
This was a real bug I encountered and documented — the entire debugging process is preserved in the `Solved Errors/populate-owner-null-issue/` directory with solution documentation, code comparisons, and a visual guide.

---

## Challenge 2: Migrating from Native MongoDB Driver to Mongoose

### The Problem
Midway through development, I realized that using the native MongoDB driver for user operations was causing inconsistencies with the Mongoose-based repository and issue models. The `populate()` feature — which I needed for resolving relationships — only works with Mongoose documents.

### Why It Was Difficult
- Existing user data in production (MongoDB Atlas) was stored in the native driver's format
- Repository documents had `owner` fields pointing to the old user IDs
- I couldn't just delete and recreate users — the references would break
- The migration had to be atomic: transfer users, update references, and delete old records without leaving the database in an inconsistent state

### The Complexity
I had to write a dedicated migration script (`migrateUsers.js`) that:
1. Connected to MongoDB using BOTH the native driver AND Mongoose simultaneously
2. Read users from the old collection
3. Created new Mongoose-compatible user documents
4. Updated all repository `owner` references to point to the new user IDs
5. Deleted the old native collection records
6. Handled edge cases like duplicate emails and missing fields

---

## Challenge 3: Designing the VCS Directory Structure

### The Problem
In a real version control system like Git, the internal `.git/` folder has a complex structure with objects, refs, HEAD, and pack files. I needed to design a simplified but functional directory structure that could support init, add, commit, push, pull, and revert operations.

### Why It Was Difficult
- The staging area needed to be separate from committed files
- Each commit needed to be an independent snapshot (not a diff) for simplicity
- The directory structure had to map cleanly to S3 keys for push/pull operations
- Reverting required access to complete file states, not just patches

### The Design Tradeoff
I chose **snapshot-based commits** (copying entire files) over **diff-based commits** (storing only changes). This uses more storage but greatly simplifies the revert operation — you just copy files back from the commit directory instead of applying a chain of patches in reverse.

---

## Challenge 4: Bridging CLI and HTTP Modes

### The Problem
The VCS engine was originally built as a CLI tool that operates on the local file system. When I needed to expose the same operations through HTTP endpoints for the web interface, I couldn't simply reuse the CLI code because:
- CLI operates on the user's local file system using `process.cwd()`
- HTTP server operates on the server's file system
- The HTTP endpoints need to receive file content in the request body, not read from local paths
- Multiple repositories need to be managed simultaneously on the server (one per user/repo)

### Why It Was Difficult
The fundamental assumption of the CLI code — that there's one repository in the current working directory — doesn't hold for a web server that serves multiple users and repositories simultaneously. I had to redesign the file path logic to support multiple isolated repository directories.

---

## Challenge 5: CORS Configuration Between React and Express

### The Problem
When the React frontend (running on Vite's dev server at `http://localhost:5173`) tried to make API requests to the Express backend (running at `http://localhost:3333`), the browser blocked the requests with CORS errors.

### Why It Happened
Browsers enforce the Same-Origin Policy — requests from one origin (protocol + domain + port) to a different origin are blocked unless the server explicitly allows them with CORS headers. Since the frontend and backend run on different ports during development, every API call was a cross-origin request.

### The Subtlety
It wasn't just about adding `cors()` middleware. Preflight `OPTIONS` requests for requests with custom headers (like `Authorization: Bearer`) needed to be handled correctly. The `Authorization` header is not a "simple header" under CORS rules, so every authenticated request triggers a preflight check.

---

## Challenge 6: JWT Token Management on the Frontend

### The Problem
Managing the JWT lifecycle on the frontend had several edge cases:
- Token needs to be stored somewhere persistent (survives page refresh)
- Token must be attached to every API request automatically
- Expired or invalid tokens need to be detected and handled gracefully (redirect to login)
- Logging out must clear the token completely

### Why It Was Difficult
- Using `localStorage` for token storage means it persists across sessions, but it's vulnerable to XSS attacks. I had to weigh this tradeoff.
- Without a centralized request handler, I would need to add token logic in every single API call function.
- When the backend returns a 401 (token expired), the frontend needs to clear state AND redirect — but this can trigger infinite redirect loops if not handled correctly.

---

## Challenge 7: Compound Unique Index on Repository Name + Owner

### The Problem
I needed to enforce that a single user cannot create two repositories with the same name, but different users CAN have repositories with the same name. A simple `unique: true` on the `name` field would prevent any two repos from having the same name across all users.

### Why It Was Difficult
- MongoDB's default `unique` constraint is per-field, not per-combination
- I needed a compound unique index on `(name, owner)` — unique together, not individually
- Mongoose schema-level `unique: true` on a single field doesn't support compound constraints
- The error message from a duplicate key violation needed to be caught and translated into a user-friendly message

---

## Challenge 8: Handling File Content via HTTP for VCS Operations

### The Problem
The CLI `add` command works by copying a file from the local file system. But in the web interface, users type file content into a text area. The server needs to receive the file name and content via HTTP body, create the file on the server, and add it to the staging area.

### Why It Was Difficult
- File content can contain special characters, newlines, and binary data that need to be properly serialized in JSON request bodies
- The server needs to create directories that don't exist yet (e.g., the first time a file is added to a new repo)
- Error handling for file write operations (disk full, permission denied, invalid file names) needed to be robust

---

## Challenge 9: State Synchronization Between Frontend and Backend

### The Problem
After performing a VCS operation (e.g., committing files), the frontend needs to update its displayed state (staged file count, commit history, status). But the VCS state lives on the server's file system, and the frontend only knows what the last API response told it.

### Why It Was Difficult
- After each operation, I needed to re-fetch the repository status
- The status endpoint needed to read the actual file system state (check if `.apnaGit/` exists, count staged files, count commits)
- If the status fetch failed or returned stale data, the UI would show incorrect information
- Toast notifications needed to appear in the correct order — success/error for the operation, then updated status

---

## Challenge 10: Building the Contribution Heatmap from Scratch

### The Problem
I wanted to replicate GitHub's contribution heatmap on the profile page. There's no library for this — I had to build it entirely from scratch using React and CSS.

### Why It Was Difficult
- The heatmap has a specific layout: 52 columns (weeks) x 7 rows (days), displayed in a horizontal scrolling grid
- Each cell needs the correct color based on activity level (5 different shades of green)
- Hover tooltips need to show the date and count for each cell
- The date calculations (generating 365 days of data, aligning to weeks) required careful date arithmetic
- The CSS grid needs to handle cells of exact sizes (12x12px) with precise gaps

---

## Challenge 11: React Router Authentication Guards

### The Problem
Certain routes should only be accessible to logged-in users (Dashboard, Profile, Repo Detail), while auth routes (Login, Signup) should redirect logged-in users to the Dashboard.

### Why It Was Difficult
- Route protection needs to check authentication state BEFORE rendering the component
- Using `useRoutes()` hook (instead of `<Route>` components) required a different pattern for implementing guards
- The guard needed to handle the timing issue: on page load, localStorage is checked, but the auth context might not be initialized yet
- Deep linking (user navigates directly to `/repo/123`) needs to redirect to login if not authenticated, then redirect back to `/repo/123` after login

---

## Challenge 12: Repository Deletion Cascading

### The Problem
When a user deletes a repository, all associated data needs to be cleaned up:
1. The repository document itself
2. All issues linked to that repository
3. The repository reference in the owner's `repositories` array

### Why It Was Difficult
- This requires three separate database operations that need to succeed together
- If the issue deletion succeeds but the user update fails, the database is left in an inconsistent state
- Mongoose doesn't provide automatic cascading deletes like SQL foreign keys with `ON DELETE CASCADE`
- I had to implement the cleanup logic manually in the controller

---

## Challenge 13: Responsive CSS Without a Framework

### The Problem
I chose to write all CSS from scratch instead of using a framework like Tailwind or Bootstrap. This meant implementing responsive layouts, component styles, animations, and a design system manually.

### Why It Was Difficult
- The three-column dashboard layout needed to collapse to a single column on mobile
- The VCS command cards grid needed to adapt from multi-column to single-column
- Form layouts, navigation, and modal dialogs all needed individual responsive handling
- Maintaining visual consistency across 10+ CSS files without a utility framework required discipline

---

## Summary of All Challenges

| # | Challenge | Category |
|---|-----------|----------|
| 1 | Mongoose populate() returning null | Database/ORM |
| 2 | Native MongoDB to Mongoose migration | Database Migration |
| 3 | VCS directory structure design | Architecture |
| 4 | Bridging CLI and HTTP modes | Architecture |
| 5 | CORS between React and Express | Networking |
| 6 | JWT token lifecycle management | Authentication |
| 7 | Compound unique index on repos | Database |
| 8 | File content via HTTP for VCS | API Design |
| 9 | Frontend-backend state sync | State Management |
| 10 | Contribution heatmap from scratch | UI/CSS |
| 11 | Authentication route guards | Frontend Routing |
| 12 | Repository deletion cascading | Database Integrity |
| 13 | Responsive CSS without framework | UI/CSS |
