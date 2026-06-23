# DevMind — Design Specification

**Date:** 2026-06-22
**Status:** Draft v1
**Author:** Bruce Ong

---

## 1. Overview

### 1.1 What DevMind Is

DevMind is an AI-powered code analysis and review system. Given a GitHub repository URL or a pull request diff, it:

1. Analyzes the codebase to learn its patterns, conventions, and architecture
2. Identifies technical debt hotspots with prioritized refactoring recommendations
3. Reviews PRs for bugs, security issues, and consistency with the existing codebase
4. Produces structured, actionable reports — not vague "consider improving this" feedback

### 1.2 What DevMind Is Not

- Not a linter. It reasons about architecture and patterns, not syntax.
- Not a static analysis tool. It uses LLMs to understand intent, not rule-based matching.
- Not a CI/CD integration (v1). It is an on-demand analysis tool.

### 1.3 Success Criteria

- Can analyze a medium-sized repo (< 50k lines) and produce a prioritized debt report in under 3 minutes.
- PR review identifies real issues (bugs, inconsistencies) — benchmarked against known-vulnerable repos.
- Every recommendation includes: severity, estimated effort, rationale, and a suggested fix.
- The system doesn't hallucinate code that doesn't exist — every finding cites actual file + line numbers.

---

## 2. High-Level Architecture

### 2.1 System Components

```
┌─────────────────────────────────────┐
│         Web Frontend                │
│     (Next.js + React + Tailwind)    │
└───────────────┬─────────────────────┘
                │ REST / SSE
┌───────────────▼─────────────────────┐
│        Backend API (FastAPI)        │
└──┬──────────┬──────────┬────────────┘
   │          │          │
┌──▼──┐  ┌───▼───┐  ┌───▼────┐
│Repo │  │Analy- │  │Review  │
│Ingr-│  │sis    │  │Engine  │
│estor│  │Agent  │  │        │
└──┬──┘  └───┬───┘  └───┬────┘
   │          │          │
┌──▼──────────▼──────────▼────────────┐
│           Storage Layer             │
│  Postgres (analysis runs, findings) │
│  Qdrant (code embeddings — AST-     │
│           aware chunking)           │
└─────────────────────────────────────┘
```

### 2.2 Component Responsibilities

| Component | Responsibility |
|---|---|
| **Repo Ingestor** | Clone repo, parse structure, chunk code (AST-aware), embed and store in Qdrant |
| **Analysis Agent** | Autonomous agent that explores the codebase to identify debt hotspots and patterns |
| **Review Engine** | Given a PR diff, produces structured review comments grounded in codebase context |
| **Storage Layer** | Postgres for analysis state and findings; Qdrant for code-aware semantic search |

### 2.3 Key Design Principles

- **AST-aware chunking.** Code is chunked at function/class boundaries, not arbitrary character limits. This is a key technical differentiator from naive RAG over code.
- **Codebase-grounded reviews.** PR feedback is always grounded in the existing codebase patterns — "this differs from how you handle X in `auth/utils.py`", not generic advice.
- **Cite, don't claim.** Every finding includes `file_path:line_number` references. No findings without evidence.
- **Agentic exploration.** The analysis agent decides what to look at next based on what it finds — it follows dependency chains, not just a flat file list.

---

## 3. Data Model

### 3.1 Postgres Schema

```sql
CREATE TABLE repositories (
  id UUID PRIMARY KEY,
  url TEXT NOT NULL,
  owner TEXT NOT NULL,
  name TEXT NOT NULL,
  default_branch TEXT NOT NULL DEFAULT 'main',
  last_ingested_at TIMESTAMPTZ,
  last_commit_sha TEXT,
  metadata JSONB DEFAULT '{}',   -- language breakdown, file count, size
  created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE analysis_runs (
  id UUID PRIMARY KEY,
  repo_id UUID NOT NULL REFERENCES repositories(id),
  kind TEXT NOT NULL CHECK (kind IN ('debt', 'pr_review', 'security')),
  status TEXT NOT NULL CHECK (status IN ('running', 'complete', 'failed')),
  input JSONB NOT NULL,           -- For PR review: {pr_url, diff}. For debt: {}
  agent_trace JSONB,
  started_at TIMESTAMPTZ DEFAULT NOW(),
  completed_at TIMESTAMPTZ
);

CREATE TABLE findings (
  id UUID PRIMARY KEY,
  run_id UUID NOT NULL REFERENCES analysis_runs(id),
  repo_id UUID NOT NULL REFERENCES repositories(id),
  kind TEXT NOT NULL CHECK (kind IN (
    'bug', 'security', 'debt', 'consistency', 'performance', 'suggestion'
  )),
  severity TEXT NOT NULL CHECK (severity IN ('critical', 'high', 'medium', 'low')),
  title TEXT NOT NULL,
  description TEXT NOT NULL,
  rationale TEXT NOT NULL,
  suggested_fix TEXT,
  effort TEXT CHECK (effort IN ('trivial', 'small', 'medium', 'large')),
  file_path TEXT,
  line_start INT,
  line_end INT,
  evidence JSONB NOT NULL,        -- [{file, lines, snippet}] — must be non-empty
  created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE prompt_versions (
  id UUID PRIMARY KEY,
  name TEXT NOT NULL,
  version INT NOT NULL,
  template TEXT NOT NULL,
  model TEXT NOT NULL,
  temperature FLOAT NOT NULL,
  metadata JSONB DEFAULT '{}',
  is_active BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE (name, version)
);
CREATE UNIQUE INDEX devmind_one_active ON prompt_versions (name) WHERE is_active = TRUE;

CREATE TABLE llm_calls (
  id UUID PRIMARY KEY,
  prompt_version_id UUID REFERENCES prompt_versions(id),
  run_id UUID REFERENCES analysis_runs(id),
  rendered_prompt TEXT NOT NULL,
  response TEXT NOT NULL,
  model TEXT NOT NULL,
  input_tokens INT,
  output_tokens INT,
  latency_ms INT,
  cost_usd NUMERIC(10,6),
  called_at TIMESTAMPTZ DEFAULT NOW()
);
```

### 3.2 Vector Store (Qdrant)

| Collection | Content | Chunking Strategy | Used For |
|---|---|---|---|
| `code_chunks` | Functions, classes, modules | AST-aware (tree-sitter) | Pattern retrieval, context for reviews |

**AST-aware chunking detail:**  
Uses `tree-sitter` to parse code into function/class/module nodes. Each chunk includes:
- The code text
- The node type (function, class, method)
- File path + line range
- Parent context (class name, module name)
- Language

This produces semantically meaningful chunks rather than arbitrary 512-token windows.

---

## 4. Component Specifications

### 4.1 Repo Ingestor

**Inputs:** GitHub URL (public repos in v1)

**Process:**
1. Clone repo to temp directory via `gitpython`
2. Walk file tree, filter to supported languages (Python, TypeScript, JavaScript, Java, Go)
3. For each file: parse with `tree-sitter`, extract function/class chunks
4. Embed each chunk with `text-embedding-3-small`
5. Upsert into Qdrant `code_chunks` collection
6. Compute language breakdown + file count → store in `repositories.metadata`

**Resilience:**
- Files > 500 lines fall back to sliding window chunking
- Unsupported languages are skipped (not failed)
- Re-ingestion is idempotent: chunks are upserted by `(repo_id, file_path, node_hash)`

### 4.2 Analysis Agent (Technical Debt Mode)

**Pattern:** Agentic exploration loop — the agent decides what to investigate based on what it finds.

**Available tools:**
```python
tools = [
    search_codebase,       # Semantic search over code_chunks
    read_file,             # Read specific file content
    get_file_list,         # List files by directory or pattern
    get_dependencies,      # Who imports this module?
    get_dependents,        # What imports this module?
    read_git_log,          # Which files change most frequently? (churn)
]
```

**Heuristics to guide exploration:**
- High churn files (frequent git changes) are debt candidates
- Files with high fan-in (many dependents) are high-risk to change
- Inconsistent patterns across similar modules suggest debt
- Large functions (> 50 lines) flagged for investigation

**Loop termination:** After 20 steps or when agent signals "analysis complete"

**Output:** Ranked list of `Finding` records with `severity`, `effort`, `evidence`

### 4.3 Review Engine (PR Review Mode)

**Inputs:** PR diff (unified diff format) + `repo_id`

**Process:**
1. Parse diff into changed files + hunks
2. For each changed file: RAG search for related existing patterns in codebase
3. LLM prompt: "Given this diff and the existing codebase patterns below, identify bugs, security issues, and inconsistencies. Cite specific lines."
4. Structured output: list of `Finding` records
5. Groundedness check: every finding references a real line in the diff or codebase

**Key differentiator from generic code review:** The review explicitly compares the PR against the existing codebase patterns retrieved via RAG. If the codebase uses a consistent error handling pattern and the PR breaks it, DevMind catches it.

### 4.4 Eval Suite

**Test cases:**
- **Bug detection:** Run review engine against diffs from known-buggy open source PRs (pulled from CVE-linked commits). Measure recall.
- **Debt accuracy:** Run analysis agent against repos with documented refactoring history. Do flagged files match what maintainers later refactored?
- **Groundedness:** Every finding must have evidence. Zero tolerance for ungrounded claims.
- **No-hallucination:** File paths + line numbers in findings must actually exist in the repo.

---

## 5. API Surface

```
POST   /api/repos                       Register + ingest a repo
GET    /api/repos                       List repos
GET    /api/repos/{id}                  Repo detail + ingestion status

POST   /api/analyze/debt                Start debt analysis for a repo
POST   /api/analyze/review              Start PR review
       body: {repo_id, pr_url} or {repo_id, diff}

GET    /api/runs/{id}                   Run status + agent trace (SSE)
GET    /api/runs/{id}/findings          All findings for a run
GET    /api/repos/{id}/findings         All findings across runs for a repo

GET    /api/admin/calls                 LLM call inspector
```

---

## 6. Frontend

| Route | Purpose |
|---|---|
| `/` | Repo list + "Analyze new repo" button |
| `/repos/[id]` | Repo overview: language breakdown, recent runs |
| `/runs/[id]` | Live agent trace stream + findings list |
| `/findings` | All findings across repos, filterable by severity/kind/file |
| `/admin/calls` | LLM observability |

**Key UX detail:** The run page streams the agent's exploration trace in real time — "Reading `auth/middleware.py`…", "High churn detected in `api/routes.py` (42 commits in 90 days)…", "Found inconsistent error handling pattern across 3 modules…". Makes the agent's reasoning visible and auditable.

---

## 7. Technical Stack

| Layer | Choice |
|---|---|
| Backend | Python 3.12 + FastAPI |
| Frontend | Next.js 15 + Tailwind |
| Database | Postgres 16 |
| Vector store | Qdrant |
| Code parsing | `tree-sitter` (AST-aware chunking) |
| Git operations | `gitpython` |
| LLM | Anthropic Claude (primary) |
| Deployment | Docker Compose |

---

## 8. Implementation Phases

| Phase | Work | Output |
|---|---|---|
| 0 | Skeleton + Docker Compose | Running services |
| 1 | Repo ingestor + AST chunking + Qdrant | Can ingest any public GitHub repo |
| 2 | Analysis agent (debt mode) | Debt report for any repo |
| 3 | Review engine (PR mode) | PR review with codebase context |
| 4 | Eval suite (bug detection, groundedness) | Measured accuracy |
| 5 | Streaming UI + observability | Demo-ready |

---

## 9. What This Demonstrates for FDE Interviews

| Concept | Where It Shows Up |
|---|---|
| **RAG over code** | AST-aware chunking + semantic code search |
| **Agentic exploration** | Agent decides what to read based on findings |
| **Tool use** | 6 tools: search, read, list, deps, git log |
| **Context management** | Large codebases can't fit in context — RAG solves this |
| **Structured outputs** | Typed `Finding` records with required evidence |
| **Groundedness / no hallucination** | File+line citations, eval suite verifies |
| **LLM-as-judge** | Groundedness checker, quality rubrics |
| **Evals** | Bug detection recall against CVE benchmarks |
| **Observability** | Full agent trace per run |
| **Domain expertise** | You're a 3-year production engineer — you know what good code review looks like |

---

## 10. Out of Scope (v1)

- Private repo support (requires GitHub App + OAuth)
- CI/CD integration (GitHub Actions, GitLab CI)
- Auto-fix PR generation
- Multi-language support beyond Python/TS/JS/Java/Go
- IDE plugins
