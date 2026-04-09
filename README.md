# An-Advanced-Web-Based-System-for-Project-Scheduling-and-Risk-Analysis
An Advanced Web-Based System for Project Scheduling and Risk Analysis using CPM, PERT, and Monte Carlo Simulation

<div align="center">

**A full-stack web application for quantitative project scheduling using CPM, PERT, and Monte Carlo simulation.**

Built with FastAPI · React · PostgreSQL · NetworkX · D3.js

[![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)](https://react.dev)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)](https://postgresql.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)](https://typescriptlang.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

[Features](#-features) · [Screenshots](#-screenshots) · [Architecture](#-architecture) · [Getting Started](#-getting-started) · [API Docs](#-api-documentation) · [Algorithms](#-algorithms) · [Contributing](#-contributing)

</div>

---

## 📖 About

**CritPath** is a project scheduling and simulation tool designed for project managers, engineers, and students. It implements core quantitative project management techniques taught in operations research and industrial engineering courses — specifically **IE 705: Quantitative Methods in Project Management** at IIT Bombay.

Unlike lightweight task trackers (Trello, Asana) that focus on daily task management, CritPath focuses on **planning and analysis**: breaking down a project into a Work Breakdown Structure, computing the mathematically optimal schedule using the Critical Path Method, estimating probabilistic completion dates with PERT, and running Monte Carlo simulations to quantify schedule risk.

### Who is this for?

- **Project Managers** in construction, manufacturing, infrastructure, and engineering who need CPM/PERT analysis
- **Students** studying operations research, project management, or industrial engineering who want an interactive tool to visualize scheduling algorithms
- **Teams** planning complex projects with many interdependent tasks and uncertain durations
- **Anyone** who needs more than a Kanban board — who needs to answer questions like *"What's the probability we finish by March 15?"*

### What problems does it solve?

| Problem | How CritPath solves it |
|---|---|
| "Which tasks can delay the entire project?" | CPM identifies the **critical path** — the longest chain of dependent tasks with zero float |
| "How long will this realistically take?" | PERT combines optimistic, most likely, and pessimistic estimates into a weighted expected duration |
| "What's the chance we finish on time?" | PERT probability uses the normal distribution to compute P(completion ≤ target date) |
| "I don't trust single-point estimates" | Monte Carlo runs 10,000 simulations sampling from Beta-PERT distributions, giving P50/P80/P90 dates |
| "I can't see the big picture" | WBS tree breaks the project into a visual hierarchy; network diagram shows all dependencies at a glance |
| "Gantt charts in Excel are painful" | Interactive Gantt with drag-to-reschedule, dependency arrows, and critical path highlighting |

---

##  Features

###  Work Breakdown Structure (WBS)

- **Hierarchical task decomposition** — unlimited nesting depth
- **Auto WBS numbering** — 1.0 → 1.1 → 1.1.1 → 1.1.2 → 1.2
- **Duration rollup** — parent tasks automatically sum children's durations
- **Percent complete rollup** — weighted average from leaf tasks
- **Interactive tree view** — expand/collapse, drag-to-reorder, add/edit/delete nodes
- **Leaf-only scheduling** — only bottom-level work packages get scheduled; summary tasks are computed

###  Critical Path Method (CPM)

- **Forward pass** — computes Early Start (ES) and Early Finish (EF) for every task
- **Backward pass** — computes Late Start (LS) and Late Finish (LF) for every task
- **Total Float** — TF = LS − ES (how much a task can slip without delaying the project)
- **Free Float** — FF = min(ES of successors) − EF (how much a task can slip without affecting any successor)
- **Critical path identification** — tasks where Total Float = 0 form the critical path
- **Cycle detection** — rejects circular dependencies with a clear error message
- **Dependency types** — Finish-to-Start (FS), Start-to-Start (SS), Finish-to-Finish (FF), Start-to-Finish (SF) with lead/lag support

### PERT (Program Evaluation and Review Technique)

- **Three-point estimates** — Optimistic (O), Most Likely (M), Pessimistic (P) per task
- **Expected duration** — Te = (O + 4M + P) / 6
- **Variance** — σ² = ((P − O) / 6)²
- **Project completion probability** — uses the Central Limit Theorem:
  - Project mean = sum of Te on critical path
  - Project variance = sum of σ² on critical path
  - P(T ≤ target) = Φ(z) where z = (target − mean) / σ
- **Interactive probability calculator** — enter a target date, see the probability with a normal curve visualization

###  Monte Carlo Simulation

- **Beta-PERT distribution sampling** — more realistic than triangular distribution; uses shape parameter λ=4
- **Configurable iterations** — 1,000 to 50,000 simulations
- **Full CPM recomputation** per iteration — captures critical path shifts (different paths may become critical under different duration samples)
- **Statistical output** — min, max, mean, standard deviation, P50, P80, P90
- **Histogram visualization** — frequency distribution with percentile markers
- **Background processing** — runs as a Celery task with real-time progress updates
- **Stored results** — past simulations saved for comparison

### Visualizations

| Visualization | Description |
|---|---|
| **WBS Tree** | Collapsible hierarchical tree (D3.js / react-d3-tree) |
| **Network Diagram** | Activity-on-node DAG with critical path in red (D3.js) |
| **Gantt Chart** | Timeline bars with dependency arrows, float visualization, drag-to-reschedule |
| **Schedule Table** | Sortable table: WBS#, Task, Duration, ES, EF, LS, LF, TF, FF, Critical? |
| **PERT Curve** | Normal distribution with shaded area showing P(T ≤ target) |
| **Monte Carlo Histogram** | Frequency bars with P50/P80/P90 vertical markers |

### Supporting Features

- **User authentication** — register, login, JWT-based sessions
- **Multi-project support** — create and manage multiple projects
- **Project dashboard** — overview cards with project duration, critical path length, task count
- **PDF export** — network diagram + Gantt chart + schedule table + simulation results
- **Responsive design** — works on desktop and tablet
- **Dark mode** — system-preference aware

---

## Architecture

### System Overview

```
┌─────────────────────────────────────────────────┐
│              React Frontend (Vite)               │
│  WBS Tree · Network Diagram · Gantt · Histogram  │
└──────────────────────┬──────────────────────────┘
                       │ REST API (JSON)
┌──────────────────────▼──────────────────────────┐
│              FastAPI Backend                      │
│  Auth · Projects · WBS · Dependencies · Schedule  │
├──────────────────┬───────────────────────────────┤
│  Scheduling      │  Monte Carlo Engine           │
│  Engine          │  (Celery Background Task)     │
│  ─────────────   │  ────────────────────────     │
│  CPM (NetworkX)  │  Beta-PERT Sampling (SciPy)   │
│  PERT (SciPy)    │  10K iterations × CPM         │
└────────┬─────────┴──────────┬────────────────────┘
         │                    │
    ┌────▼────┐         ┌────▼────┐
    │PostgreSQL│         │  Redis  │
    │  Tasks   │         │ Celery  │
    │  WBS     │         │ broker  │
    │  Deps    │         │ + cache │
    │  Sims    │         │         │
    └─────────┘         └─────────┘
```

### Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| Frontend | React 18, TypeScript, Vite | UI framework |
| UI Components | Shadcn/ui, Tailwind CSS | Design system |
| Visualizations | D3.js, Recharts | Network diagram, Gantt, histogram |
| WBS Tree | react-d3-tree | Collapsible hierarchy |
| Backend | FastAPI, Python 3.12 | REST API, WebSocket |
| ORM | SQLAlchemy 2.0, Alembic | Database access, migrations |
| Graph Algorithms | NetworkX | CPM topological sort, cycle detection |
| Statistics | NumPy, SciPy | Beta-PERT distribution, normal CDF |
| Background Jobs | Celery | Monte Carlo long-running tasks |
| Database | PostgreSQL 16 | Persistent storage |
| Message Broker | Redis 7 | Celery broker + job status cache |
| Auth | JWT (PyJWT) | Stateless authentication |
| Testing | pytest, Vitest, Playwright | Backend, frontend, E2E |
| CI/CD | GitHub Actions | Automated pipeline |
| Containerization | Docker, Docker Compose | Development + production |

### Project Structure

```
critpath/
│
├── backend/
│   ├── app/
│   │   ├── main.py                 # FastAPI application entry point
│   │   ├── config.py               # Environment settings (pydantic-settings)
│   │   ├── database.py             # Async SQLAlchemy engine + session
│   │   ├── celery_app.py           # Celery configuration
│   │   │
│   │   ├── models/                 # SQLAlchemy ORM models
│   │   │   ├── user.py
│   │   │   ├── project.py
│   │   │   ├── task.py             # Task + TaskDependency
│   │   │   └── simulation.py       # SimulationResult
│   │   │
│   │   ├── auth/                   # Authentication module
│   │   │   ├── router.py           # POST /register, /login, /refresh
│   │   │   ├── service.py          # JWT + bcrypt password hashing
│   │   │   ├── dependencies.py     # get_current_user dependency
│   │   │   └── schemas.py
│   │   │
│   │   ├── projects/               # Project management
│   │   │   ├── router.py           # CRUD endpoints
│   │   │   ├── service.py
│   │   │   └── schemas.py
│   │   │
│   │   ├── wbs/                    # Work Breakdown Structure
│   │   │   ├── router.py           # Tree CRUD, reorder, rollup
│   │   │   ├── service.py          # Auto numbering, rollup logic
│   │   │   └── schemas.py
│   │   │
│   │   ├── scheduling/             # ★ CPM + PERT core engine
│   │   │   ├── router.py           # /compute, /critical-path, /floats
│   │   │   ├── cpm_engine.py       # Forward/backward pass, float calc
│   │   │   ├── pert_engine.py      # Te, σ², completion probability
│   │   │   └── schemas.py
│   │   │
│   │   ├── simulation/             # ★ Monte Carlo engine
│   │   │   ├── router.py           # POST /simulate, GET /results
│   │   │   ├── monte_carlo.py      # Celery task: sample → CPM → repeat
│   │   │   └── schemas.py
│   │   │
│   │   └── utils/
│   │       ├── pagination.py
│   │       └── exceptions.py
│   │
│   ├── tests/
│   │   ├── test_cpm_engine.py      # CPM validation against textbook
│   │   ├── test_pert_engine.py     # PERT probability validation
│   │   ├── test_monte_carlo.py     # Statistical validation
│   │   ├── test_wbs.py             # Tree operation tests
│   │   └── test_api/               # API integration tests
│   │
│   ├── alembic/                    # Database migrations
│   ├── requirements.txt
│   └── Dockerfile
│
├── frontend/
│   ├── src/
│   │   ├── pages/
│   │   │   ├── Login.tsx
│   │   │   ├── Register.tsx
│   │   │   ├── Dashboard.tsx       # Project list + summary cards
│   │   │   ├── WBSView.tsx         # Interactive WBS tree
│   │   │   ├── NetworkDiagram.tsx   # D3 activity-on-node graph
│   │   │   ├── GanttChart.tsx       # Timeline + dependency arrows
│   │   │   ├── ScheduleTable.tsx    # ES/EF/LS/LF/TF/FF table
│   │   │   ├── PertCalculator.tsx   # Probability calculator + curve
│   │   │   └── MonteCarlo.tsx       # Histogram + percentile markers
│   │   │
│   │   ├── components/
│   │   │   ├── wbs/                # WBSTree, WBSNode, AddTaskForm
│   │   │   ├── network/            # NetworkGraph, NetworkNode
│   │   │   ├── gantt/              # GanttBar, DependencyArrow
│   │   │   ├── simulation/         # HistogramChart, PercentileMarkers
│   │   │   └── shared/             # Navbar, Sidebar, LoadingSpinner
│   │   │
│   │   ├── hooks/                  # useSchedule, useSimulation, useWBS
│   │   ├── lib/                    # API client, TypeScript types
│   │   └── App.tsx
│   │
│   ├── package.json
│   ├── tsconfig.json
│   ├── vite.config.ts
│   └── Dockerfile
│
├── docker-compose.yml              # Local development
├── docker-compose.prod.yml         # Production deployment
├── .github/
│   └── workflows/
│       ├── backend.yml             # pytest + lint
│       └── frontend.yml            # vitest + build
├── .env.example
├── Makefile
├── LICENSE
└── README.md                       # ← You are here
```

---

## Getting Started

### Prerequisites

- [Docker](https://docs.docker.com/get-docker/) and [Docker Compose](https://docs.docker.com/compose/install/)
- Git

### Quick Start

```bash
# 1. Clone the repository
git clone https://github.com/yourusername/critpath.git
cd critpath

# 2. Copy environment variables
cp .env.example .env

# 3. Start all services
docker compose up -d

# 4. Run database migrations
docker compose exec backend alembic upgrade head

# 5. Open the app
# Frontend: http://localhost:3000
# Backend API docs: http://localhost:8000/docs
```

### Manual Setup (without Docker)

#### Backend

```bash
cd backend

# Create virtual environment
python -m venv venv
source venv/bin/activate        # Linux/Mac
# venv\Scripts\activate         # Windows

# Install dependencies
pip install -r requirements.txt

# Set environment variables
export DATABASE_URL=postgresql+asyncpg://critpath:critpath@localhost:5432/critpath
export REDIS_URL=redis://localhost:6379/0
export JWT_SECRET=your-secret-key

# Run migrations
alembic upgrade head

# Start server
uvicorn app.main:app --reload --port 8000
```

#### Frontend

```bash
cd frontend

# Install dependencies
npm install

# Set API URL
echo "VITE_API_URL=http://localhost:8000" > .env.local

# Start dev server
npm run dev
```

#### Celery Worker (for Monte Carlo)

```bash
cd backend
celery -A app.celery_app worker --loglevel=info --concurrency=4
```

### Environment Variables

| Variable | Default | Description |
|---|---|---|
| `DATABASE_URL` | `postgresql+asyncpg://critpath:critpath@db:5432/critpath` | PostgreSQL connection string |
| `REDIS_URL` | `redis://redis:6379/0` | Redis connection string |
| `JWT_SECRET` | (required) | Secret key for JWT token signing |
| `JWT_ACCESS_TOKEN_EXPIRE_MINUTES` | `30` | Access token lifetime |
| `JWT_REFRESH_TOKEN_EXPIRE_DAYS` | `7` | Refresh token lifetime |
| `VITE_API_URL` | `http://localhost:8000` | Backend URL for frontend |

---

## API Documentation

FastAPI auto-generates interactive API documentation:

- **Swagger UI**: `http://localhost:8000/docs`
- **ReDoc**: `http://localhost:8000/redoc`

### Key Endpoints

#### WBS

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/projects/{id}/wbs` | Get full WBS tree (nested JSON) |
| `POST` | `/api/projects/{id}/wbs/tasks` | Add task to WBS |
| `PATCH` | `/api/wbs/tasks/{task_id}` | Update task details/estimates |
| `DELETE` | `/api/wbs/tasks/{task_id}` | Delete task + subtree |
| `GET` | `/api/projects/{id}/wbs/rollup` | Get rollup metrics |

#### Scheduling (CPM/PERT)

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/projects/{id}/schedule/compute` | Run CPM/PERT engine |
| `GET` | `/api/projects/{id}/schedule/critical-path` | Get critical path tasks |
| `GET` | `/api/projects/{id}/schedule/results` | Full schedule table |
| `GET` | `/api/projects/{id}/schedule/network` | Network diagram data |
| `GET` | `/api/projects/{id}/schedule/gantt` | Gantt chart data |
| `POST` | `/api/projects/{id}/schedule/pert-probability` | Completion probability |

#### Monte Carlo

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/projects/{id}/simulate` | Start simulation (async) |
| `GET` | `/api/projects/{id}/simulate/{job_id}` | Get simulation results |
| `GET` | `/api/projects/{id}/simulations` | List past simulations |

### Example: Compute Schedule

```bash
curl -X POST http://localhost:8000/api/projects/{project_id}/schedule/compute \
  -H "Authorization: Bearer {token}"
```

**Response:**

```json
{
  "project_duration": 54.2,
  "critical_path": [
    { "id": "...", "title": "Foundation", "duration": 5, "es": 0, "ef": 5 },
    { "id": "...", "title": "Framing", "duration": 8, "es": 5, "ef": 13 },
    { "id": "...", "title": "Plumbing", "duration": 6, "es": 13, "ef": 19 }
  ],
  "critical_path_variance": 8.44,
  "tasks": {
    "task-uuid-1": {
      "duration": 5.0,
      "es": 0, "ef": 5, "ls": 0, "lf": 5,
      "total_float": 0, "free_float": 0,
      "is_critical": true
    }
  }
}
```

### Example: PERT Probability

```bash
curl -X POST http://localhost:8000/api/projects/{project_id}/schedule/pert-probability \
  -H "Authorization: Bearer {token}" \
  -H "Content-Type: application/json" \
  -d '{"target_days": 60}'
```

**Response:**

```json
{
  "target_days": 60,
  "project_mean_duration": 54.2,
  "project_std_dev": 2.91,
  "z_score": 1.99,
  "probability": 0.9767,
  "interpretation": "97.7% chance of finishing in 60 days"
}
```

### Example: Monte Carlo Simulation

```bash
# Start simulation
curl -X POST http://localhost:8000/api/projects/{project_id}/simulate \
  -H "Authorization: Bearer {token}" \
  -H "Content-Type: application/json" \
  -d '{"iterations": 10000, "distribution": "beta-pert"}'

# Response: { "job_id": "abc-123", "status": "running" }

# Poll for results
curl http://localhost:8000/api/projects/{project_id}/simulate/abc-123 \
  -H "Authorization: Bearer {token}"
```

**Response:**

```json
{
  "status": "completed",
  "iterations": 10000,
  "min_days": 38.4,
  "max_days": 72.1,
  "mean_days": 54.2,
  "std_dev": 5.8,
  "p50_days": 53.8,
  "p80_days": 59.1,
  "p90_days": 62.4,
  "histogram_data": [
    { "bin_start": 38, "bin_end": 40, "count": 12 },
    { "bin_start": 40, "bin_end": 42, "count": 87 },
    { "bin_start": 42, "bin_end": 44, "count": 215 }
  ]
}
```

---

## Algorithms

### Critical Path Method (CPM)

The CPM engine models the project as a Directed Acyclic Graph (DAG) where nodes are tasks and edges are dependencies.

**Forward Pass** — determines the earliest each task can start/finish:

```
For each task in topological order:
    ES = max(EF of all predecessors + lag)    # first task: ES = 0
    EF = ES + duration
```

**Backward Pass** — determines the latest each task can start/finish without delaying the project:

```
For each task in reverse topological order:
    LF = min(LS of all successors - lag)      # last task: LF = project duration
    LS = LF - duration
```

**Float Calculation:**

```
Total Float = LS - ES    (or equivalently, LF - EF)
Free Float  = min(ES of successors) - EF
Critical Path = all tasks where Total Float = 0
```

### PERT Estimates

For each task with three-point estimates:

```
Expected duration:  Te = (O + 4M + P) / 6
Variance:           σ² = ((P - O) / 6)²
```

For the entire project (Central Limit Theorem):

```
Project mean:     μ = Σ Te  (critical path tasks only)
Project variance: σ² = Σ σ² (critical path tasks only)
Project std dev:  σ = √(σ²)

P(complete ≤ T) = Φ((T - μ) / σ)    where Φ is the standard normal CDF
```

### Monte Carlo Simulation

```
For i = 1 to N (e.g., 10,000):
    For each task:
        Sample duration from Beta-PERT(O, M, P)
    Run CPM forward pass with sampled durations
    Record project completion time

Compute percentiles from the N recorded completion times
```

**Beta-PERT Distribution:**

```
μ = (O + 4M + P) / 6
α = 1 + 4(μ - O) / (P - O)
β = 1 + 4(P - μ) / (P - O)

Sample X ~ Beta(α, β)
Duration = O + X × (P - O)
```

The Beta-PERT distribution is preferred over triangular because it assigns more weight near the most likely value, producing more realistic duration samples.

---

## Testing

### Run All Tests

```bash
# Backend tests
docker compose exec backend pytest -v

# Frontend tests
docker compose exec frontend npm test

# E2E tests
docker compose exec frontend npx playwright test
```

### Test Categories

| Category | What it validates |
|---|---|
| `test_cpm_engine.py` | Forward/backward pass against textbook examples with known ES/EF/LS/LF/TF/FF values |
| `test_pert_engine.py` | Te and σ² calculations, probability output matches z-table |
| `test_monte_carlo.py` | Statistical properties: mean converges, percentiles are monotonic, distribution shape |
| `test_wbs.py` | Tree CRUD, auto-numbering, cascade delete, rollup calculations |
| `test_api/` | Auth flow, CRUD operations, permission checks, error handling |
| Vitest | React component rendering, hook behavior |
| Playwright | Full user flow: create project → build WBS → compute → simulate → view results |

### Validating CPM Against Textbook

The CPM engine is tested against the classic textbook example:

```
Task    Duration    Predecessors
A       3           -
B       5           -
C       2           A
D       4           A, B
E       3           C
F       2           D
G       5           D, E
```

Expected results:
- Project duration: **14 days**
- Critical path: **B → D → G**
- Task A: ES=0, EF=3, LS=1, LF=4, TF=1
- Task B: ES=0, EF=5, LS=0, LF=5, TF=0 (critical)

---

## Roadmap

- [x] Project architecture & design
- [ ] **Phase 1** — Foundation: Auth, projects, Docker setup
- [ ] **Phase 2** — WBS: Tree CRUD, auto-numbering, rollup
- [ ] **Phase 3** — CPM/PERT: Engine, network diagram, Gantt, schedule table
- [ ] **Phase 4** — Monte Carlo: Celery jobs, histogram, percentiles
- [ ] **Phase 5** — Polish: PDF export, dark mode, responsive, testing, deploy

### Future Enhancements

- [ ] EVM (Earned Value Management) — S-curves, SPI/CPI tracking
- [ ] CCPM (Critical Chain) — buffer management, fever charts
- [ ] Crashing — time-cost tradeoff optimization
- [ ] Resource leveling & smoothing
- [ ] Risk management — risk matrix, EMV, tornado diagrams
- [ ] AHP — Analytic Hierarchy Process for project selection
- [ ] Real-time collaboration via WebSockets
- [ ] Mobile app (React Native)

---

## Academic Background

This project implements concepts from **IE 705: Quantitative Methods in Project Management** (Department of Industrial Engineering and Operations Research, IIT Bombay).

### Concepts Implemented

| IE 705 Topic | Implementation |
|---|---|
| Work Breakdown Structure | Interactive WBS tree with hierarchical numbering and duration/completion rollup |
| Network analysis (CPM) | NetworkX-based DAG with forward pass, backward pass, and float computation |
| PERT | Three-point estimates, expected duration (Te), variance (σ²), and normal distribution probability |
| Simulation | Monte Carlo with Beta-PERT sampling, 10K iterations, histogram output with confidence intervals |

### References

- Shtub, A., Bard, J. F. and Globerson, S. (1994). *Project Management: Engineering, Technology and Implementation*. Prentice Hall, Englewood Cliffs, USA.
- Goodpasture, J. C. (2003). *Quantitative Methods in Project Management*. J Ross Publishing, Boca Raton, Florida, USA.
- Meredith, J. R. and Mantel Jr, S. J. (2004). *Project Management: A Managerial Approach*. John Wiley, New York.

---

## Contributing

Contributions are welcome! Please read the following before submitting a PR:

1. **Fork** the repository
2. **Create** a feature branch: `git checkout -b feature/my-feature`
3. **Commit** changes: `git commit -m "Add my feature"`
4. **Push** to branch: `git push origin feature/my-feature`
5. **Open** a Pull Request

### Development Guidelines

- Backend code follows [PEP 8](https://pep8.org/) with type hints
- Frontend code follows ESLint + Prettier configuration
- All new features must include tests
- CPM/PERT changes must validate against textbook examples
- Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/)

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

## Acknowledgements

- **IE 705 Course**, IIT Bombay — for the theoretical foundation
- [NetworkX](https://networkx.org/) — graph algorithms for CPM
- [SciPy](https://scipy.org/) — statistical distributions for PERT and Monte Carlo
- [D3.js](https://d3js.org/) — network diagram and Gantt chart visualization
- [FastAPI](https://fastapi.tiangolo.com/) — high-performance Python API framework
- [Shadcn/ui](https://ui.shadcn.com/) — beautiful, accessible UI components

---

<div align="center">


[⬆ Back to top](#-critpath--project-scheduling--simulation-tool)

</div>
