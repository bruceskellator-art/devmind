# DevMind

> AI-powered code review and technical debt analyzer — grounded in your actual codebase.

DevMind analyzes GitHub repositories to identify technical debt hotspots and reviews pull requests for bugs, security issues, and inconsistencies. Unlike generic code review tools, every finding is grounded in the existing codebase patterns via AST-aware RAG — it tells you not just that something is wrong, but how it differs from what your codebase already does.

**Status:** Specification phase. Implementation incoming.

## Why

Generic AI code review gives vague, context-free suggestions. DevMind is built around two principles:

1. **Codebase-aware review.** PR feedback is grounded in the existing patterns of the repo being reviewed, retrieved via semantic search over AST-chunked code.
2. **Evidence-required findings.** Every finding cites `file_path:line_number`. No claim without proof.

## The Stack

Python + FastAPI backend, Next.js frontend, Postgres + Qdrant, `tree-sitter` for AST-aware chunking, Anthropic Claude for analysis. Agentic exploration loop built on raw tool-use calls.

## The Spec

See [docs/specs/2026-06-22-devmind-design.md](docs/specs/2026-06-22-devmind-design.md) for the full design.

## Roadmap

- **Phase 0** — Project skeleton
- **Phase 1** — Repo ingestor with AST-aware chunking + Qdrant
- **Phase 2** — Analysis agent (technical debt mode)
- **Phase 3** — Review engine (PR review mode)
- **Phase 4** — Eval suite (bug detection recall, groundedness)
- **Phase 5** — Streaming UI + observability

## License

MIT
