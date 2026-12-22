# AGENTS.md — Vault3D Repository Instructions

This file defines architecture rules, coding standards, and verification workflows for AI coding agents working in the **Vault3D** codebase.

---

## 1. Project Overview & Tech Stack

**Vault3D** is an AI-ready, content-addressed 3D asset version control system built with:
- **Backend & Protocols (`crates/vault3d-server`):** Rust (`tokio`), **Salvo** web framework, `rmcp` (Model Context Protocol server at `/mcp/v1`), and standalone HTTP/2 sync protocol (`/proto/v1`).
- **Core CAS & Chunking (`crates/vault3d-core`):** `fastcdc` (64 KiB average variable chunking), `blake3` content addressing, `zstd` compression, and Merkle DAG types (`Commit`, `Tree`, `AssetManifest`).
- **ORM & Migrations (`crates/vault3d-migration`, `crates/vault3d-entity`):** **SeaORM** (`sea-orm`, `sea-orm-migration`, `sea-orm-cli`) targeting **PostgreSQL 16+** with `pgvector`.
- **Blob Storage:** `object_store` crate (MinIO, AWS S3, Cloudflare R2, or Local FS).
- **CLI (`crates/vault3d-cli`):** `clap`, `reqwest`, `redb` (local working-tree state).
- **Frontend (`web/`):** React 19, TypeScript, Vite, Tailwind CSS, `@react-three/fiber`, and **`three/webgpu`** (`WebGPURenderer` + TSL).

---

## 2. Hard Architectural Rules (Do Not Violate)

1. **NEVER Store Raw 3D Binaries in PostgreSQL:**
   - Do not create `BYTEA` or Large Object columns for `.blend`, `.fbx`, `.glb`, `.exr`, or raw chunks.
   - PostgreSQL stores **only** relational metadata, Merkle DAG pointers, `AssetManifest` chunk lists, `JSONB` 3D telemetry, `pgvector` embeddings, and file locks.
   - All binary chunks and pre-built `.glb` web previews must go through `object_store` (S3/MinIO) using presigned URLs or chunk streaming.

2. **Respect Auto-Generated SeaORM Entities (`crates/vault3d-entity`):**
   - Do **not** manually edit generated files inside `crates/vault3d-entity/src/` unless adding custom `Relation` implementations or `ActiveModelBehavior` hooks in designated extension modules.
   - All schema changes must start as a Rust migration in `crates/vault3d-migration/src/`, followed by running `sea-orm-cli generate entity`.

3. **Use SeaORM + Raw SQL Escape Hatches Properly:**
   - Use SeaORM `Entity` and `ActiveModel` for standard CRUD (repositories, branches, locks, users, AI tokens, commits).
   - For `pgvector` cosine similarity (`<=>`), recursive DAG walks (`WITH RECURSIVE`), and bulk chunk `UNNEST` checks, use `Statement::from_sql_and_values(...)` or `Expr::cust(...)` via SeaORM's `DatabaseConnection`—do not add raw `sqlx` pools alongside SeaORM.

4. **Three.js WebGPU Compatibility (`web/`):**
   - Always use `three/webgpu` (`WebGPURenderer`) with async `await renderer.init()`.
   - **Never** use legacy `ShaderMaterial`, `RawShaderMaterial`, or `onBeforeCompile` GLSL hacks—they fail on `WebGPURenderer`. Write custom shaders using **TSL (`three/tsl`)** and `NodeMaterial`.

5. **AI Agent Branch Isolation:**
   - Endpoints under `/mcp/v1` must default write operations (`commit_asset`) to `ai/{agent_id}/{task_id}` branches unless explicitly authorized by a human-scoped token. Never bypass pessimistic file locks (`file_locks` table) during checkout or commit.
6. **Declarative Game Repo Hydration (`vault3d.toml` → `v3d-assets/`):**
   - External game repositories must **never** commit binary 3D models directly to Git. Instead, they commit only a lightweight manifest (`vault3d.toml` and `vault3d.lock`) specifying the Vault3D host URL, asset paths, and pinned commit hashes, while keeping `v3d-assets/` gitignored.
   - The `v3d sync` command (`crates/vault3d-cli`) must hydrate `v3d-assets/` deterministically by fetching only missing FastCDC chunks via `/proto/v1`, verifying `BLAKE3` hashes, and supporting automated triggers (Git `post-checkout` hooks, engine build scripts, and CI caches).


---

## 3. Workspace Commands & Verification

Before finishing any task, run the relevant checks for the crates/packages you modified:

### Infrastructure & Database
```bash
# Start PostgreSQL (pgvector) and MinIO
docker compose up -d postgres minio

# Apply SeaORM migrations
cargo run -p vault3d-migration -- up

# Regenerate SeaORM entities after any migration change
sea-orm-cli generate entity \
  -u "\$DATABASE_URL" \
  -o crates/vault3d-entity/src \
  --with-serde both
```

### Rust Workspace (`crates/*`)
```bash
# Format, lint, and type-check all crates
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings

# Run unit and integration tests
cargo test --workspace
```

### React + Three.js Frontend (`web/`)
```bash
cd web
npm run lint
npm run build   # Must pass `tsc` type-checking and Vite bundle build
```

---

## 4. Coding Conventions

### Rust (`vault3d-*`)
- **Error Handling:** Use `thiserror` for library errors in `vault3d-core` and map domain errors cleanly to Salvo HTTP status codes (`StatusError`) via a unified `AppError` implementing `salvo::Writer`.
- **State Injection in Salvo:** Extract shared services (`DatabaseConnection`, `Arc<dyn ObjectStore>`, config) via `depot.obtain::<T>()`.
- **Hashing & Integrity:** Always verify `BLAKE3` hashes when receiving chunks from clients or reassembling manifests during `pull`/`checkout`. Never trust client-reported byte sizes without verification.
- **No Blocking I/O on Tokio Runtime:** Offload heavy `FastCDC` chunking, `zstd` compression, and headless Blender subprocesses to `tokio::task::spawn_blocking` or dedicated worker queues.

### TypeScript / React (`web/`)
- **Strict Typing:** Avoid `any`. Keep API response types aligned with the Serde-serialized structs exported from `vault3d-core` and `vault3d-entity`.
- **3D Memory Management:** Dispose of Three.js geometries, materials, and textures when unmounting `<Viewport3D />` or switching commit revisions to prevent WebGPU VRAM leaks.

---

## 5. Directory Map for Quick Navigation

- `crates/vault3d-core/src/chunker.rs` — FastCDC chunking & BLAKE3 hashing logic.
- `crates/vault3d-core/src/dag.rs` — `Commit`, `Tree`, `AssetManifest`, and protocol DTO definitions.
- `crates/vault3d-migration/src/` — SeaORM schema definitions (`pgvector`, tables, indexes).
- `crates/vault3d-entity/src/` — Auto-generated SeaORM `Model` and `ActiveModel` structs.
- `crates/vault3d-server/src/proto/` — Standalone `/proto/v1` sync handlers (`refs`, `negotiate`, `commits`, `fetch`, `locks`).
- `crates/vault3d-server/src/mcp/` — `/mcp/v1` AI agent tools (`search_assets`, `inspect_asset`, `checkout_asset`, `commit_asset`).
- `crates/vault3d-server/src/api/` — REST JSON endpoints consumed by the React frontend.
- `web/src/components/Viewport3D.tsx` — Three.js `WebGPURenderer` & TSL diff viewer.
- `crates/vault3d-cli/src/manifest.rs` — Parser for `vault3d.toml` / `vault3d.lock` and `v3d sync` / `v3d link` hydration into `v3d-assets/`.

