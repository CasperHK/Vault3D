# Vault3D

**A Git-like, content-addressed 3D asset version control system powered by Rust (Salvo), PostgreSQL, S3 Object Storage, and React.**

Vault3D provides a standalone, Git-inspired protocol (`add`, `edit`, `delete`, `push`, `pull`, `lock`) tailored for large 3D models, textures, and scenes—eliminating Git LFS repository bloat while providing a modern web UI for visual inspection and team collaboration.

---

## Architecture Overview

Vault3D separates **version state & metadata** from **raw binary payloads**:

1. **Client / CLI (`v3d`):** Splits 3D files (`.blend`, `.fbx`, `.glb`, `.exr`) into variable-sized chunks using **FastCDC** and hashes each chunk with **BLAKE3**.
2. **Rust Backend (`Salvo`):** Serves both the standalone binary sync protocol (for CLI/DCC tools) and the REST/JSON API (for the React web app).
3. **PostgreSQL (`sqlx`):** Stores repositories, commits, directory trees, ordered `AssetManifest` chunk lists, pessimistic file locks, and 3D metadata (polycount, bounding boxes).
4. **Object Storage (`object_store`):** Stores deduplicated, `zstd`-compressed binary chunks and web-ready `.glb` previews in S3, MinIO, Cloudflare R2, or local disk.
5. **React Frontend:** Interactive web dashboard with branch history, lock management, and a Three.js / React Three Fiber 3D viewport powered by presigned object URLs.

```text
┌───────────────────┐       Standalone Protocol       ┌──────────────────────────────┐
│  CLI / DCC Tool   │ ◄─────────────────────────────► │       Rust Salvo Server      │
│ (FastCDC + BLAKE3)│     (Negotiate, Push, Pull)     │  • Sync Protocol Endpoints   │
└───────────────────┘                                 │  • REST API for React UI     │
                                                      └───────┬──────────────┬───────┘
┌───────────────────┐           REST / JSON                   │              │
│  React Frontend   │ ◄───────────────────────────────────────┘              │
│ (Three.js Viewer) │ ◄──────────── Presigned URLs (Direct Stream) ──────────┤
└───────────────────┘                                                        ▼
                                                      ┌──────────────┐ ┌──────────────┐
                                                      │  PostgreSQL  │ │ Object Store │
                                                      │ (DAG, Locks, │ │ (S3 / MinIO  │
                                                      │  Chunk Index)│ │  Raw Chunks) │
                                                      └──────────────┘ └──────────────┘
```

---

## Project Structure

```text
vault3d/
├── Cargo.toml                      # Rust workspace manifest
├── docker-compose.yml              # Local PostgreSQL + MinIO development stack
├── migrations/                     # SQLx PostgreSQL schema migrations
│   └── 0001_initial_schema.sql
├── crates/
│   ├── vault3d-core/               # Merkle DAG types, FastCDC chunker, BLAKE3 hasher, protocol DTOs
│   ├── vault3d-server/             # Salvo web server, sync protocol handlers, SQLx + object_store
│   └── vault3d-cli/                # CLI (`v3d`) for init, add, edit, delete, push, pull, lock
└── web/                            # React + TypeScript + Vite frontend
    ├── package.json
    └── src/
        ├── api/                    # Typed client for Salvo REST endpoints
        ├── components/
        │   ├── Viewport3D.tsx      # React Three Fiber / Three.js model & diff viewer
        │   ├── CommitTree.tsx      # Visual commit & branch history graph
        │   └── LockBadge.tsx       # Real-time binary file lock status
        └── pages/
            ├── RepoBrowser.tsx     # Asset tree, metadata inspector, and download triggers
            └── AssetDetail.tsx     # Revision history, chunk deduplication stats, 3D preview
```

---

## Tech Stack

| Component | Technologies |
| :--- | :--- |
| **Backend & Protocol** | Rust, `salvo`, `tokio`, `serde`, `postcard` |
| **Chunking & Hashing** | `fastcdc`, `blake3`, `zstd` |
| **Database** | PostgreSQL 16+, `sqlx` (compile-time checked queries & migrations) |
| **Blob & Chunk Storage** | `object_store` (MinIO, AWS S3, Cloudflare R2, Local FS) |
| **Frontend** | React 19, TypeScript, Vite, Tailwind CSS, `@react-three/fiber` |
| **CLI** | `clap`, `reqwest`, `redb` (local working-tree state), `indicatif` |

---

## Standalone Model Access Protocol

Vault3D uses an HTTP/2 protocol implemented in **Salvo** to handle model creation, modification, deletion, and retrieval without overloading PostgreSQL:

| Operation | Method & Endpoint | Flow |
| :--- | :--- | :--- |
| **Discover Refs** | `GET /proto/v1/{repo}/refs` | Returns current branch heads and commit hashes. |
| **Negotiate Push** | `POST /proto/v1/{repo}/negotiate` | Client sends candidate `BLAKE3` chunk hashes; Salvo checks PostgreSQL and returns only missing hashes + presigned upload URLs. |
| **Upload Chunk** | `PUT /proto/v1/{repo}/chunks/{hash}` | Fallback direct streaming upload of `zstd`-compressed chunks to object storage if presigned S3 URLs are disabled. |
| **Commit Changes (Add / Edit / Delete)** | `POST /proto/v1/{repo}/commits` | Submits new `Tree` and `AssetManifest` (recording added, modified, or deleted paths) and executes an atomic Compare-And-Swap (CAS) ref update in PostgreSQL. |
| **Fetch Manifest / Pull** | `POST /proto/v1/{repo}/fetch` | Resolves `want`/`have` commits from PostgreSQL and returns missing manifests plus presigned chunk download URLs. |
| **Lock / Unlock** | `POST /proto/v1/{repo}/locks` | Acquires or releases exclusive pessimistic locks on binary file paths in PostgreSQL. |

---

## Quick Start

### 1. Start Infrastructure (PostgreSQL & MinIO)

```bash
docker compose up -d postgres minio
```

### 2. Configure and Run the Salvo Server

```bash
cp .env.example .env
# Edit .env with DATABASE_URL=postgres://vault3d:secret@localhost:5432/vault3d
# and S3_ENDPOINT=http://localhost:9000

# Run SQLx migrations and start the Salvo backend
cargo install sqlx-cli
sqlx migrate run
cargo run -p vault3d-server
```

### 3. Start the React Frontend

```bash
cd web
npm install
npm run dev
```

### 4. Use the CLI (`v3d`) to Manage 3D Models

```bash
# Install CLI locally
cargo install --path crates/vault3d-cli

# Initialize workspace and link remote Salvo server
v3d init
v3d remote add origin http://localhost:8080/proto/v1/studio/mecha-game

# Add, edit, or delete models
v3d lock models/mech_rig.blend
v3d add models/mech_rig.blend textures/armor_normal.png
v3d rm models/deprecated_prop.fbx
v3d commit -m "Update mech rig hydraulics and remove old prop"

# Push only changed chunks to object storage and update PostgreSQL DAG
v3d push origin main
```

---

## Garbage Collection

Deleting an asset via `v3d rm` removes its entry from the new `Tree` snapshot in PostgreSQL while preserving historical commits. A background task in `vault3d-server` periodically scans for chunk hashes with zero remaining references in PostgreSQL (after branch retention windows expire) and purges them from object storage.

---

## License

Dual-licensed under [Apache-2.0](LICENSE-APACHE) or [MIT](LICENSE-MIT).
