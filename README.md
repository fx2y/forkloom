# forkloom

Multi-tenant durable agent control plane built on Postgres Row-Level Security (RLS), DBOS crash-resilient workflows, content-addressed S3 storage (SeaweedFS), and a live RPC agent runtime.

## Architecture

`forkloom` separates durable orchestration, tenant isolation, and immutable artifact storage into a deterministic, replayable control plane:

- **Multi-Tenant Isolation (Postgres FORCE RLS)**: Transaction-local scope (`set_config('app.org_id'|'app.ws_id'|'app.member_id', ..., true)`) enforces org/workspace/member isolation directly in Postgres across runs, events, sandboxes, documents, and scoped key-value overlays, with DBOS-backed promotion workflows (`member -> workspace -> org`).
- **Durable Execution (DBOS)**: Runs, actor mailboxes, sandbox lifecycles, and document ingestion execute as crash-recoverable DBOS workflows keyed by `runId` / `actorId`, backed by an append-only SQL event log and deterministic step-hash truth ledger (`steps`, `links`, `sessions_index`).
- **Content-Addressed Storage (SeaweedFS / S3 CAS)**: Artifacts are immutable and keyed by exact byte `sha256` under `cas/aa/<sha256>`, with relational metadata (`artifact`, `artifact_alias`) in Postgres.
- **RPC Agent Runtime (`pi`)**: Drives live agent sessions over JSON-RPC stdio (`pi --mode rpc`) with deterministic SSE event streaming, truthful send semantics (`prompt`, `followUp`, `steer`, `abort`), sandboxed execution, and composable skills/extensions.
- **Cite-First Document Ingest**: Deterministic OCR parsing (`GLM-OCR`), normalized chunk/span indexing, and run-owned retrieval (`/runs/:runId/doc/search`, `/runs/:runId/doc/resolve`) without external vector DB sidecars.
- **Contract-First Surface**: JSON Schema contracts (`contracts/v0`, `contracts/v1`) and generated TypeScript types validate API payloads and event envelopes across `api` and `web`.

## Repository Layout

```text
forkloom/
├── apps/
│   ├── api/            # Express API, DBOS workflows, Postgres RLS migrations, CAS/RPC/doc/skill services
│   ├── web/            # Vite/TypeScript thread inbox & run lab UI (SSE trace, WILL-RUN preview, files)
│   └── pi-mock/        # Deterministic local mock RPC server for offline testing
├── packages/
│   ├── contracts/      # JSON Schema validator & TypeScript contract typegen
│   ├── shared/         # Canonical JSON, hashing, ULID run IDs, shared utilities
│   └── worker/         # Optional standalone DBOS worker seam
├── contracts/          # Versioned v0/v1 JSON schemas and fixtures
├── extensions/         # First-party agent extensions (will-run, artifact-widget, structured-wizard)
├── skills/             # First-party skill packs (policy-qa, contract-review, invoice-extract, meeting-to-actions)
├── tests/              # Unit, contract, and live integration test suites
├── docs/               # Architecture Decision Records (ADRs) and operator runbooks
└── mise-tasks/         # Declarative mise verification, fault-injection, and golden-replay tasks
```

## Core Invariants

- **Frozen v0 Nouns**: `Message`, `Artifact`, `Workflow`, `Skill`, `Extension` (plus `ArtifactRef`), with additive `v1` run contracts (`RunSpec`, `RunState`, `RunEvent`) under `contracts/v1`.
- **Run-Owned Public Surface**: Preview, files, commands, truth, skills, and document retrieval remain owned under `/runs/:runId/*`; UI slash aliases (`/skills`, `/skill:<name>`) stay client-side.
- **CAS Immutability**: Artifact bytes are content-addressed by `sha256` and never overwritten; metadata links are append-only.
- **DB-Enforced Tenancy**: Every tenant table uses `FORCE ROW LEVEL SECURITY` with transaction-scoped `set_config(..., true)` — never session-level `SET` or app-only filtering.
- **Declarative Tooling**: Local services and tasks are orchestrated with `mise` and `fnox` (no `.env*` files).

## Quickstart

### Prerequisites

- [mise](https://mise.jdx.dev/) (provisions Node 24, pnpm, Python 3.12, `uv`, `fnox`, `jq`, `ripgrep`)
- Docker / Docker Compose (for local Postgres, SeaweedFS, and runtime containers)

### Offline Verification (No Docker or Secrets Required)

```bash
pnpm install
pnpm run lint
pnpm run typecheck
pnpm run test:unit
pnpm -C apps/web exec vitest run -c vitest.config.ts
pnpm run test:contract
pnpm run test:contracts
```

### Full Local Stack

```bash
mise trust
mise install
MISE_EXPERIMENTAL=1 mise prep
MISE_EXPERIMENTAL=1 mise run bootstrap
MISE_EXPERIMENTAL=1 mise run svc
```

Services expose:

| Service | Port | Purpose |
| --- | --- | --- |
| `api` | `8080` | Control-plane HTTP/SSE API & DBOS orchestrator |
| `web` | `5173` | Inbox/thread actor UI & run lab |
| `postgres` | `5432` | Relational truth ledger, RLS tenancy & DBOS state |
| `seaweed s3` | `8333` | S3-compatible CAS blob storage (`cas/aa/<sha256>`) |
| `seaweed master` | `9333` | SeaweedFS cluster master |

To run with the optional worker profile or enforce a live `pi` provider (`~/.pi/agent/auth.json`):

```bash
MISE_EXPERIMENTAL=1 mise run svc:worker
PI_RPC_STRICT_REAL=1 MISE_EXPERIMENTAL=1 mise run svc
```

### Secrets (`fnox` + `age`)

Sensitive credentials (`DBOS_SYSTEM_DATABASE_URL`, `S3_ACCESS_KEY`, `S3_SECRET_KEY`, `ZAI_KEY`) are managed via `fnox` (`age` provider) rather than `.env` files:

```bash
fnox set ZAI_KEY '<your-key>' --provider age -P dev
MISE_EXPERIMENTAL=1 mise run bootstrap:secrets
```

## HTTP & SSE API Surface

### Artifacts (`v0`)

- `POST /artifacts` — multipart (`file`) or raw byte upload into CAS
- `GET /artifacts/:sha256` — stream immutable bytes
- `GET /artifacts/:sha256/meta` — fetch artifact metadata
- `POST /artifacts/:sha256/link` — append parent/metadata links
- `GET /health` — dependency health map (`pg`, `s3`, `pi`, `api`)

### Runs (`v1`)

- `POST /runs` — create and launch a durable run workflow
- `GET /runs/:runId/events` — stream append-only `RunEvent` frames over SSE
- `POST /runs/:runId/commands` — issue `prompt`, `followUp`, `steer`, `abort`, or approval commands
- `GET /runs/:runId/truth` — fetch step hashes, causal links, and artifact provenance
- `GET /runs/:runId/files` / `POST /runs/:runId/files/export` — inspect and export sandbox workspace files
- `GET /runs/:runId/skills` / `POST /runs/:runId/skills/preview` — discover and preview run-scoped skills
- `POST /runs/:runId/doc/search` / `POST /runs/:runId/doc/resolve` — cite-first document search and span resolution

### Actors (`v1`)

- `POST /actors` / `GET /actors` / `GET /actors/:actorId` — manage serialized actor mailbox executors
- `POST /actors/:actorId/messages` — enqueue mailbox messages
- `GET /actors/:actorId/events` — replay and tail append-only `ActorEvent` streams over SSE (`Last-Event-ID` or `?since=<seq>`)

## Quick Smoke Examples

Upload and verify a CAS artifact:

```bash
curl -fsS -F file=@README.md http://localhost:8080/artifacts | tee /tmp/artifact.json
SHA=$(jq -r .sha256 /tmp/artifact.json)
curl -fsS http://localhost:8080/artifacts/$SHA/meta | jq .
```

Start a run and inspect its truth ledger:

```bash
RUN_ID=$(node -e 'import("./packages/shared/src/run-id.ts").then(m => console.log(m.createRunId()))')
curl -fsS http://localhost:8080/runs \
  -H 'content-type: application/json' \
  -d "{\"runId\":\"$RUN_ID\",\"scope\":\"team\",\"userMsg\":\"reply with one concise line\",\"attachments\":[{\"sha256\":\"$SHA\"}]}" | jq .
curl -N http://localhost:8080/runs/$RUN_ID/events
curl -fsS http://localhost:8080/runs/$RUN_ID/truth | jq '.run.runId, (.steps|length), (.links|length)'
```

## Verification Gates

Full stack integration, replay determinism, fault-injection, and tenancy RLS suites are exposed through `.mise.toml`:

```bash
MISE_EXPERIMENTAL=1 mise run check:lint
MISE_EXPERIMENTAL=1 mise run check:type
MISE_EXPERIMENTAL=1 mise run check:unit
MISE_EXPERIMENTAL=1 mise run check:contract
MISE_EXPERIMENTAL=1 mise run test:int
MISE_EXPERIMENTAL=1 mise run golden
MISE_EXPERIMENTAL=1 mise run fault
MISE_EXPERIMENTAL=1 mise run ci:force
```

See [docs/adr/](docs/adr/) for architecture decision records and [docs/runbook/c5-doc-ingest.md](docs/runbook/c5-doc-ingest.md) for the document ingestion runbook.

## License

Licensed under the [Apache License 2.0](LICENSE).
