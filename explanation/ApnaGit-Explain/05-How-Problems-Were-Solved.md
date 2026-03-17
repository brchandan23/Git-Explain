# 5. How the Problems Were Solved

This document explains the approach taken to troubleshoot and resolve each challenge described in the Challenges document. Each solution includes the debugging process, the fix, and why this approach was chosen.

---

## Solution 1: Fixing Mongoose `populate()` Returning Null

### Debugging Process
1. First, I checked the database directly using MongoDB Compass to confirm that the `owner` field in repository documents contained valid ObjectIds.
2. The ObjectIds were present, but when I ran `Repository.find().populate("owner")`, the owner field came back as `null`.
3. I realized the issue was that users had been created using the native MongoDB driver, which stored them in a collection named differently than what Mongoose's `User` model expected.
4. I verified by running `db.users.find()` vs `db.User.find()` in MongoDB shell — the documents were in different collections.

### The Fix
Two-part solution:
1. **Immediate fix**: Ensured the Mongoose model name matches the collection where users are stored by adding `{ collection: 'users' }` as a schema option, or by using the model name that Mongoose pluralizes to match the existing collection.
2. **Long-term fix**: Wrote the migration script (`migrateUsers.js`) to move all users into a Mongoose-managed collection with proper ObjectId types.

### Why This Approach
Rather than patching the symptom (forcing collection names), I chose to fix the root cause by migrating the data. This ensures all future queries, population, and validations work correctly through Mongoose.

---

## Solution 2: Database Migration Script (`migrateUsers.js`)

### The Approach
I wrote a dedicated migration script that runs as a one-time operation:

```javascript
// Connect using BOTH native driver and Mongoose simultaneously
const nativeClient = await MongoClient.connect(MONGODB_URI);
await mongoose.connect(MONGODB_URI);

// 1. Read old users from native collection
const oldUsers = await nativeDb.collection('users').find().toArray();

// 2. Create new Mongoose-compatible users
for (const oldUser of oldUsers) {
    const newUser = await User.create({
        username: oldUser.username,
        email: oldUser.email,
        password: oldUser.password  // already hashed
    });

    // 3. Update all repos pointing to old user ID
    await Repository.updateMany(
        { owner: oldUser._id },
        { owner: newUser._id }
    );
}

// 4. Clean up old collection
await nativeDb.collection('users').drop();
```

### Why This Approach
- **Dual connection**: Using both native driver and Mongoose ensures I can read from the old format and write in the new format in the same script.
- **Owner reference update**: Critical step — without updating repository `owner` fields, all repos would become orphaned.
- **Atomic per-user**: Each user migration (create + update refs) completes before moving to the next, so a failure mid-migration leaves partially migrated data that can be cleaned up.
- **One-time script**: This runs once, not on every server start. It's a migration utility, not application logic.

---

## Solution 3: VCS Directory Structure Design

### The Approach
I designed a simplified but functional directory structure:

```
.apnaGit/
├── staging/         ← files staged for next commit
├── commits/
│   ├── <uuid-1>/   ← complete snapshot of committed files
│   │   ├── file1.js
│   │   ├── file2.js
│   │   └── commit.json   ← { message, date }
│   └── <uuid-2>/
│       ├── file1.js
│       └── commit.json
└── config.json      ← { bucket: "apnagits3" }
```

### Key Design Decisions

**Snapshot-based commits (not diffs)**:
- Each commit directory contains the COMPLETE state of all staged files at that point
- Pro: Reverting is trivial — just copy files from the commit dir back to working dir
- Pro: Each commit is self-contained and independent
- Con: Uses more storage than diff-based approach
- Why: For a learning project, clarity and simplicity outweigh storage efficiency

**UUID-based commit IDs**:
- No need for a hash computation over file contents
- Globally unique without coordination
- Simple to generate with the `uuid` library

**Flat staging area**:
- Single `staging/` directory holds files to be committed
- After commit, staging is cleared
- Simple mental model: add files → commit → stage is empty

---

## Solution 4: Bridging CLI and HTTP Modes

### The Approach
I created a separate **`vcsController.js`** that reimplements the VCS operations for HTTP use, with key differences from the CLI versions:

```javascript
// CLI version (init.js) - uses process.cwd()
const repoPath = path.resolve(process.cwd(), ".apnaGit");

// HTTP version (vcsController.js) - uses server-managed path per repo
const repoPath = path.join(__dirname, "..", ".apnaGit-repos", repoId);
```

### Key Differences

| Aspect | CLI Mode | HTTP Mode |
|--------|----------|-----------|
| Base path | `process.cwd()/.apnaGit/` | `server/.apnaGit-repos/<repoId>/` |
| File input | Local file system path | HTTP request body (content string) |
| Output | Console messages | JSON responses with status codes |
| Multi-repo | One repo per directory | Multiple repos in `.apnaGit-repos/` |

### Why This Approach
- **Separate controller**: Rather than trying to make the CLI code work for both modes (which would require complex conditionals), I created a dedicated HTTP controller. This follows the Single Responsibility Principle.
- **Repository isolation**: Each repo gets its own subdirectory under `.apnaGit-repos/`, identified by `repoId`. This allows multiple repos to exist on the server simultaneously.
- **Content via body**: The HTTP `add` endpoint accepts `{ repoId, fileName, content }` in the request body, creates the file on the server side. This is fundamentally different from the CLI which copies an existing file.

---

## Solution 5: CORS Configuration

### The Fix

```javascript
// Backend index.js
const cors = require("cors");
app.use(cors({ origin: "*" }));
```

### Why `origin: "*"` Works Here
- During development, the frontend runs on `localhost:5173` and backend on `localhost:3333`
- `origin: "*"` allows requests from any origin
- For production, this should be restricted to the specific frontend domain
- The `cors` middleware automatically handles preflight `OPTIONS` requests, including allowing the `Authorization` header

### The Debugging Process
1. Saw `Access-Control-Allow-Origin` error in browser console
2. Added `cors()` middleware — fixed simple GET requests
3. POST requests with `Content-Type: application/json` still failed — needed to ensure `cors()` is applied before routes
4. Requests with `Authorization` header showed preflight errors — `cors()` middleware handles this automatically when configured correctly

---

## Solution 6: JWT Token Management

### The Solution: Axios Interceptors

```javascript
// Request interceptor - attaches token to every request
API.interceptors.request.use((config) => {
    const token = localStorage.getItem("token");
    if (token) {
        config.headers.Authorization = `Bearer ${token}`;
    }
    return config;
});

// Response interceptor - handles expired/invalid tokens
API.interceptors.response.use(
    (response) => response,
    (error) => {
        if (error.response?.status === 401) {
            localStorage.removeItem("token");
            localStorage.removeItem("userId");
            window.location.href = "/auth";
        }
        return Promise.reject(error);
    }
);
```

### Why This Approach
- **Centralized**: Token attachment and 401 handling happen in ONE place, not in every API function
- **Automatic**: Every request gets the token without the developer remembering to add it
- **Graceful degradation**: On 401, the user is smoothly redirected to login without seeing a broken page
- **No infinite loops**: The redirect to `/auth` happens via `window.location.href` (full page navigation), not React Router, which prevents the redirect from triggering another API call

---

## Solution 7: Compound Unique Index

### The Fix

```javascript
// In repoModel.js
RepositorySchema.index({ name: 1, owner: 1 }, { unique: true });
```

### How It Works
- This creates a compound index where the combination of `(name, owner)` must be unique
- User A can have repo "myapp" AND User B can also have repo "myapp"
- User A CANNOT have two repos named "myapp"

### Error Handling in Controller

```javascript
// In repoController.js - check for duplicate before creating
const existingRepo = await Repository.findOne({ name, owner: userId });
if (existingRepo) {
    return res.status(400).json({
        error: "Repository with this name already exists"
    });
}
```

### Why Both
- The database index is the ground truth — it prevents duplicates even if the application check is bypassed
- The application-level check provides a user-friendly error message instead of a raw MongoDB duplicate key error

---

## Solution 8: File Content via HTTP

### The Approach

```javascript
// HTTP endpoint for adding files
async function addFileHTTP(req, res) {
    const { repoId, fileName, content } = req.body;
    const stagingPath = path.join(repoBasePath, repoId, "staging");

    // Create staging directory if it doesn't exist
    await fs.mkdir(stagingPath, { recursive: true });

    // Write file content from request body
    await fs.writeFile(
        path.join(stagingPath, fileName),
        content,
        "utf8"
    );

    res.json({ message: `File ${fileName} added to staging` });
}
```

### Why This Approach
- **Content in body**: The frontend sends file content as a JSON string in the request body. This avoids multipart form data complexity for text files.
- **`{ recursive: true }`**: The staging directory may not exist yet (first file added to a new repo). Using `recursive: true` in `mkdir` handles both cases (exists and doesn't exist) without needing a separate check.
- **UTF-8 encoding**: Explicitly specifying encoding ensures consistent behavior across platforms.

---

## Solution 9: Frontend-Backend State Synchronization

### The Approach
After every VCS operation, the frontend re-fetches the repository status:

```javascript
// After committing
const handleCommit = async () => {
    try {
        await vcsAPI.commit(repoId, message);
        showToast("Commit successful!", "success");

        // Re-fetch status to update the UI
        const statusRes = await vcsAPI.getStatus(repoId);
        setStatus(statusRes.data);

        // Re-fetch commit history
        const historyRes = await vcsAPI.getHistory(repoId);
        setCommits(historyRes.data.commits);
    } catch (error) {
        showToast(error.message, "error");
    }
};
```

### Why This Approach
- **Source of truth on server**: The server's file system is the source of truth for VCS state. The frontend always re-fetches after mutations.
- **No optimistic updates**: For a VCS where data integrity matters, I avoid optimistic UI updates. The displayed state always reflects the actual server state.
- **Sequential operations**: The status fetch happens AFTER the commit operation succeeds. If the commit fails, the status is not re-fetched (the old state remains accurate).

---

## Solution 10: Building the Heatmap

### The Approach

```javascript
function HeatMap() {
    // Generate 365 days of data
    const generateData = () => {
        const data = [];
        const today = new Date();
        for (let i = 364; i >= 0; i--) {
            const date = new Date(today);
            date.setDate(date.getDate() - i);
            data.push({
                date: date.toISOString().split("T")[0],
                count: Math.floor(Math.random() * 5)
            });
        }
        return data;
    };

    // Color mapping
    const getColor = (count) => {
        const colors = ["var(--bg-tertiary)", "#0e4429", "#006d32", "#26a641", "#39d353"];
        return colors[Math.min(count, 4)];
    };

    // Render as grid of colored squares
    return (
        <div className="heatmap-grid">
            {data.map((day, i) => (
                <div
                    key={i}
                    className="heatmap-cell"
                    style={{ backgroundColor: getColor(day.count) }}
                    title={`${day.date}: ${day.count} contributions`}
                />
            ))}
        </div>
    );
}
```

### CSS Layout

```css
.heatmap-grid {
    display: flex;
    flex-wrap: wrap;
    flex-direction: column;
    height: 96px;  /* 7 rows × (12px + 2px gap) */
    gap: 2px;
    overflow-x: auto;
}

.heatmap-cell {
    width: 12px;
    height: 12px;
    border-radius: 2px;
}
```

### Why This Approach
- **Column-first layout**: Using `flex-direction: column` with a fixed height creates the week-column layout where days flow from Sunday to Saturday, then wrap to the next week.
- **Random data**: Currently uses random data as a placeholder. In production, this would be driven by actual commit activity from the database.
- **GitHub's exact colors**: I used GitHub's actual contribution color values for visual authenticity.

---

## Solution 11: Authentication Route Guards

### The Approach

```javascript
// Routes.jsx
function ProjectRoutes() {
    const userId = localStorage.getItem("userId");
    const location = useLocation();

    // Redirect unauthenticated users to login
    if (!userId && location.pathname !== "/auth" && location.pathname !== "/signup") {
        return <Navigate to="/auth" replace />;
    }

    // Redirect authenticated users away from auth pages
    if (userId && (location.pathname === "/auth" || location.pathname === "/signup")) {
        return <Navigate to="/" replace />;
    }

    return useRoutes([
        { path: "/", element: <Dashboard /> },
        { path: "/auth", element: <Login /> },
        // ... other routes
    ]);
}
```

### Why This Approach
- **Check before rendering**: The guard checks auth state before the route resolver runs, preventing flash of unauthorized content.
- **`replace` prop**: Using `<Navigate replace />` replaces the current history entry instead of pushing, so the back button doesn't return to the blocked page.
- **Whitelist approach**: Only `/auth` and `/signup` are accessible without authentication. Everything else requires a userId.

---

## Solution 12: Cascading Repository Deletion

### The Approach

```javascript
async function deleteRepositorybyId(req, res) {
    const { id } = req.params;

    // 1. Find the repository first
    const repo = await Repository.findById(id);

    // 2. Delete all associated issues
    await Issue.deleteMany({ repository: id });

    // 3. Remove repo reference from owner's repositories array
    await User.findByIdAndUpdate(repo.owner, {
        $pull: { repositories: id }
    });

    // 4. Delete the repository itself
    await Repository.findByIdAndDelete(id);

    res.json({ message: "Repository deleted successfully" });
}
```

### Why This Approach
- **Ordered operations**: The sequence matters — find repo first (to get the owner ID), delete children (issues), update parent (user), then delete the repo.
- **`$pull` operator**: MongoDB's `$pull` atomically removes the repo ID from the user's `repositories` array without needing to read-modify-write the entire array.
- **`deleteMany` for issues**: Since all issues for a repo are being deleted, `deleteMany` is more efficient than deleting them one by one.

### What I Would Improve
In a production system, I would wrap these operations in a MongoDB transaction for true atomicity. If step 3 fails after step 2 succeeds, the issues are already deleted but the user still references a repo that's about to be deleted.

---

## Solution 13: Responsive CSS Without a Framework

### The Approach
I used a systematic CSS architecture:

1. **CSS Custom Properties for consistency**:
```css
:root {
    --bg-primary: #0d1117;
    --text-primary: #e6edf3;
    --spacing-md: 16px;
    --radius-md: 8px;
}
```

2. **Component-scoped CSS files**: Each component has its own `.css` file (navbar.css, dashboard.css, repo.css, etc.) to prevent global style conflicts.

3. **Media queries for breakpoints**:
```css
/* Dashboard: 3-column → 1-column */
@media (max-width: 1024px) {
    .dashboard-layout {
        grid-template-columns: 1fr;
    }
    .dashboard-sidebar-left,
    .dashboard-sidebar-right {
        display: none;
    }
}
```

4. **CSS Grid and Flexbox for layouts**: Grid for page-level layouts (dashboard columns, profile layout), Flexbox for component-level arrangements (navbar items, button groups).

### Why This Approach
- **Full control**: No framework bloat — every pixel is intentional
- **Performance**: Only the CSS I actually need is loaded, no unused utility classes
- **Learning value**: Writing CSS from scratch demonstrates deep understanding of layout, positioning, and responsive design — which is valuable in interviews
- **Maintainability**: CSS Custom Properties mean I can change the entire color scheme by modifying a few variables

---

## Summary

| Challenge | Solution Approach | Key Takeaway |
|-----------|------------------|--------------|
| populate() null | Migration script + correct model naming | Always ensure ORM model names match database collections |
| Database migration | Dual-connection migration script | Never assume data format — write migration utilities |
| VCS directory structure | Snapshot-based with staging area | Choose simplicity over optimization for learning projects |
| CLI ↔ HTTP bridge | Separate controller with repo-isolated paths | Single Responsibility — don't force one codebase to serve two paradigms |
| CORS | `cors()` middleware with `origin: "*"` | Apply CORS before routes, understand preflight requests |
| JWT management | Axios interceptors for centralized token handling | Interceptors prevent repetitive auth code across API calls |
| Compound unique | Database index + application-level check | Defense in depth — validate at both layers |
| File content via HTTP | JSON body with content string, server-side file write | Separate data transport from file system operations |
| State sync | Re-fetch after mutations, server as source of truth | Never assume client state is correct after mutations |
| Heatmap | Flex column layout with fixed height + color mapping | flex-direction: column with fixed height creates column-first grid |
| Auth guards | Pre-render check with Navigate component | Guard before rendering prevents unauthorized content flash |
| Cascading delete | Ordered multi-step deletion with $pull | MongoDB lacks cascading deletes — implement manually |
| Responsive CSS | Custom properties + component-scoped CSS + media queries | Systematic CSS architecture scales without frameworks |
