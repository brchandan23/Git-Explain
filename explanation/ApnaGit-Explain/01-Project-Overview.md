# 1. Project Overview — ApnaGit VCS

## What Is ApnaGit VCS?

ApnaGit VCS is a **full-stack GitHub clone** that I built from scratch. It is a web-based version control system that replicates the core workflows of Git and GitHub — including repository management, version tracking (init, add, commit, push, pull, revert), user authentication, issue tracking, and a complete dashboard UI — all built as an independent, self-contained application.

The project operates in **two modes**:

1. **CLI Mode** — A command-line interface (similar to how `git` works locally) where users can run commands like `init`, `add`, `commit`, `push`, `pull`, and `revert` directly from the terminal.
2. **Web Application Mode** — A full React-based frontend with a Node.js/Express backend that exposes the same version control operations through a browser interface, along with user accounts, repository management, and issue tracking.

---

## The Problem It Solves

GitHub is a proprietary, closed-source platform. If an organization or individual wants to understand how version control systems work under the hood — or wants to self-host a lightweight alternative — there are very few simple, educational implementations available.

ApnaGit VCS solves this by:

- **Demonstrating how version control works internally** — staging areas, commit snapshots, commit history, push/pull to remote storage (AWS S3), and revert mechanisms.
- **Providing a self-hosted GitHub-like web interface** — complete with user authentication, repository CRUD, visibility controls, issue tracking, and a contribution heatmap.
- **Serving as a learning tool** — for anyone who wants to understand the architecture behind platforms like GitHub, GitLab, or Bitbucket.

---

## Main Features

### Version Control System (Core VCS)
| Feature | Description |
|---------|-------------|
| `init` | Initializes a new repository with internal directory structure (`.apnaGit/`) |
| `add` | Stages files by copying them to a staging area |
| `commit` | Creates a snapshot of staged files with a UUID-based commit ID, message, and timestamp |
| `push` | Uploads commit data to AWS S3 (remote storage) |
| `pull` | Downloads commit history from AWS S3 to local storage |
| `revert` | Restores the working directory to the state of a specific commit |

### Web Platform Features
| Feature | Description |
|---------|-------------|
| **User Authentication** | Signup and Login with JWT-based token authentication and bcrypt password hashing |
| **Repository Management** | Create, read, update, delete repositories; toggle public/private visibility |
| **Issue Tracking** | Create, update, delete issues linked to repositories with open/closed status |
| **Dashboard** | Three-column layout showing user repos, explore section, quick actions |
| **User Profiles** | Profile page with avatar, stats, edit functionality, and contribution heatmap |
| **Contribution Heatmap** | GitHub-style green-square activity visualization |
| **Real-time Support** | Socket.IO integration for future real-time collaboration features |

### Architecture Highlights
| Aspect | Detail |
|--------|--------|
| **Dual-mode operation** | Same backend serves both CLI commands and HTTP REST API |
| **Cloud storage** | AWS S3 integration for remote commit storage |
| **Database** | MongoDB Atlas with Mongoose ODM for users, repositories, and issues |
| **Authentication** | JWT tokens with middleware-based route protection |
| **Frontend** | React SPA with dark GitHub-themed design system |

---

## System Architecture (High-Level)

```
┌─────────────────────────────────────────────────────────┐
│                     Frontend (React + Vite)              │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌────────────┐ │
│  │ Auth     │ │Dashboard │ │ Repo     │ │  Profile   │ │
│  │(Login/   │ │(Repos,   │ │(VCS Cmds,│ │(Heatmap,   │ │
│  │ Signup)  │ │ Explore) │ │ History) │ │  Edit)     │ │
│  └────┬─────┘ └────┬─────┘ └────┬─────┘ └─────┬──────┘ │
│       │             │            │              │        │
│       └─────────────┴──────┬─────┴──────────────┘        │
│                            │ Axios HTTP Client           │
└────────────────────────────┼─────────────────────────────┘
                             │
                             ▼
┌────────────────────────────────────────────────────────────┐
│                Backend (Node.js + Express)                  │
│  ┌────────────────┐  ┌────────────────┐  ┌──────────────┐ │
│  │  User Routes   │  │  Repo Routes   │  │ Issue Routes │ │
│  │  /signup       │  │  /repo/create  │  │ /issue/create│ │
│  │  /login        │  │  /repo/all     │  │ /issue/all   │ │
│  │  /userProfile  │  │  /repo/:id     │  │ /issue/:id   │ │
│  └───────┬────────┘  └───────┬────────┘  └──────┬───────┘ │
│          │                   │                   │         │
│  ┌───────┴───────────────────┴───────────────────┴───────┐ │
│  │              Controllers + Middleware                  │ │
│  │         (JWT Auth, bcrypt, Mongoose ODM)               │ │
│  └───────────────────────┬───────────────────────────────┘ │
│                          │                                  │
│  ┌───────────────────────┴───────────────────────────────┐ │
│  │              VCS Routes (/vcs/*)                       │ │
│  │  init | add | commit | push | pull | revert | status  │ │
│  └───────────────────────┬───────────────────────────────┘ │
│                          │                                  │
└──────────────────────────┼──────────────────────────────────┘
                           │
              ┌────────────┴────────────┐
              ▼                         ▼
  ┌──────────────────┐      ┌──────────────────┐
  │  MongoDB Atlas   │      │    AWS S3         │
  │  (Users, Repos,  │      │  (Commit files,   │
  │   Issues)        │      │   remote storage) │
  └──────────────────┘      └──────────────────┘
```

---

## How to Explain This in an Interview

> "I built ApnaGit VCS as a full-stack GitHub clone to understand how version control systems work internally. The project has two modes — a CLI that mimics git commands like init, add, commit, push, pull, and revert, and a web interface built with React that provides a complete GitHub-like experience including user accounts, repository management, issue tracking, and a contribution heatmap. The backend runs on Node.js with Express and MongoDB, and uses AWS S3 for remote commit storage. I designed and built every layer of this project individually — from the database schemas to the REST API to the frontend components."
