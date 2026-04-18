# BA Task Manager

The **foundation layer** for a local, self-improving AI agent system. This repo starts as a straightforward full-stack task manager (.NET 8 API + React/TypeScript frontend) and will grow into the task-intake hub that feeds a Business Analyst (BA) model and, eventually, a full multi-agent pipeline.

> **Project context:** see [`docs/local-ai-agent-system-plan.md`](docs/local-ai-agent-system-plan.md) for the full architecture and roadmap. The original source document is [`docs/Local AI Agent System Plan.docx`](docs/Local%20AI%20Agent%20System%20Plan.docx).

## Why this repo exists

The long-term system has several agent layers (Task Manager → Sorting → BA → Storage) backed by a local vector database (Chroma). Before any of that, you need a clean place to:

1. **Capture** tasks quickly and reliably.
2. **Attach metadata** (type, domain, priority, status, tags) that the Task Manager Model will eventually use for routing.
3. **Persist** tasks durably so completed examples can later be fed to Chroma and the BA model.

That's what this app is. **Phase 1** of the roadmap: a working TMS you own end-to-end.

## Where this fits in the roadmap

| Phase | Focus | This repo's role |
|-------|-------|------------------|
| **1. Prove the Concept** *(current)* | Manual BA prompting on 5–6 real examples | Provides the task CRUD + schema that examples are extracted from |
| 2. Memory Layer | Store examples in Chroma, retrieve top-K | Task records become source data for embeddings |
| 3. Sorting Layer | Expert + Resolver + Confidence Review models | Task metadata feeds category routing |
| 4. Manager Layer | Task Manager Model + MCP integration | This API becomes the system of record the manager model reads from |
| 5. Build Loop | Replace proven model logic with deterministic code | Cursor + this codebase is where that replacement happens |

See [`docs/local-ai-agent-system-plan.md`](docs/local-ai-agent-system-plan.md) for the full phase descriptions.

## Architecture (current)

```
├── backend/
│   └── TaskManager/          # .NET 8 Web API
│       ├── Controllers/      # API endpoints
│       ├── Data/             # EF Core DbContext
│       ├── Models/           # Entity models & DTOs
│       └── Program.cs        # App entry point
├── frontend/                 # React 19 + TypeScript (Vite)
│   └── src/
│       ├── api/              # API client functions
│       ├── components/       # React components
│       └── types/            # TypeScript type definitions
└── docs/                     # BA / system design documents
    ├── local-ai-agent-system-plan.md
    └── Local AI Agent System Plan.docx
```

## Tech Stack

| Layer    | Technology                       |
|----------|----------------------------------|
| Backend  | .NET 8, ASP.NET Core Web API     |
| Database | SQLite via Entity Framework Core |
| Frontend | React 19, TypeScript, Vite       |

## Current features

- **Task CRUD** — Create, read, update, delete
- **Priority** — Low, Medium, High, Urgent
- **Status** — Pending, In Progress, Completed, Cancelled
- **Due dates & reminders**
- **Search & filter** — by status, priority, title/description
- **Sort** — by date, priority, title, status
- **Tags** — comma-separated
- **Soft delete** — records retained for later analysis
- **Overdue detection**

## Getting Started

### Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- [Node.js 18+](https://nodejs.org/)

### Run the Backend

```bash
cd backend/TaskManager
dotnet run
```

API starts at `http://localhost:5151`. Swagger UI at `http://localhost:5151/swagger`.

### Run the Frontend

```bash
cd frontend
npm install
npm run dev
```

Frontend starts at `http://localhost:5173` and calls the backend API.

## API Endpoints

| Method | Endpoint                  | Description                   |
|--------|---------------------------|-------------------------------|
| GET    | `/api/tasks`              | List tasks (with filters)     |
| GET    | `/api/tasks/{id}`         | Get a single task             |
| POST   | `/api/tasks`              | Create a task                 |
| PUT    | `/api/tasks/{id}`         | Update a task                 |
| PATCH  | `/api/tasks/{id}/status`  | Update task status            |
| DELETE | `/api/tasks/{id}`         | Soft-delete a task            |

### Query Parameters (`GET /api/tasks`)

| Param    | Description                                                    |
|----------|----------------------------------------------------------------|
| status   | `Pending`, `InProgress`, `Completed`, `Cancelled`              |
| priority | `Low`, `Medium`, `High`, `Urgent`                              |
| search   | Full-text search in title and description                      |
| sortBy   | `createdAt`, `dueDate`, `priority`, `title`, `status`          |
| sortDir  | `asc`, `desc`                                                  |

## What's next (BA-flavored)

Near-term work that sets us up for the BA model in Phase 2:

- [ ] Capture a `source_type` field (e.g. *support ticket*, *feature request*, *bug*) — matches the Sorting Layer's categories
- [ ] Add a `resolution` / `outcome` text field so completed tasks become full training examples
- [ ] Add *expected behavior* vs *actual behavior* fields for tasks of type *support troubleshooting*
- [ ] Export endpoint: dump completed tasks in a format Chroma can ingest
- [ ] Document 5–6 real VA tickets as the first BA prompt examples in `docs/examples/`
