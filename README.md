# Vault3D

**An AI-ready, Git-like content-addressed 3D asset version control system powered by Rust (Salvo + SeaORM), PostgreSQL (`pgvector`), S3 Object Storage, and React.**

![README Banner](./assets/readme_banner.jpg)

Vault3D combines a standalone binary sync protocol (`add`, `edit`, `delete`, `push`, `pull`, `lock`) with a native **Model Context Protocol (MCP)** interface—allowing both human 3D artists and autonomous AI agents (OpenCode, Claude, Blender `bpy` pipelines) to semantically search, inspect, generate, and version large 3D models without Git LFS bloat.


![Interface](./assets/interface.jpg)
![Administrator Page](./assets/admin-page.jpg)

---

## Key Capabilities

* **Content-Defined Chunking (FastCDC + BLAKE3):** Splits large binary files (`.blend`, `.fbx`, `.glb`, `.exr`) into variable-size chunks (64 KiB average). Edits only upload and store modified chunks in object storage.
* **Standalone Model Access Protocol:** Built on **Rust Salvo** over HTTP/2 with `zstd` streaming compression, graph negotiation, and direct S3/MinIO presigned URL transfers—keeping heavy binary payloads completely out of PostgreSQL.
* **Full Entity & Migration Management (SeaORM):** Uses `sea-orm-migration` and `sea-orm-cli` for end-to-end PostgreSQL schema management, auto-generated `Model` / `ActiveModel` entities, and Serde-ready JSON serialization, with raw SQL escape hatches for `pgvector` and recursive DAG queries.
* **AI-Ready via Model Context Protocol (MCP):** Exposes `/mcp/v1` endpoints so AI agents can query 3D telemetry (polycounts, bounding boxes, material slots), acquire pessimistic locks, checkout files for headless Blender editing, and commit generated assets with full provenance.
* **Semantic & Geometric Search (`pgvector`):** Automatically extracts structural 3D `JSONB` metadata and multi-angle thumbnail embeddings on commit, enabling natural-language queries (e.g., *"sci-fi crate under 5k tris with PBR textures"*).
* **Safe AI Branch Isolation:** Restricts AI agent API tokens to `ai/{agent}/{task}` branches by default so human artists can visually review 3D diffs in the **React** + **Three.js (`WebGPURenderer`)** web UI before merging to `main`.
* **Zero-Bloat Game Repo Integration:** Keep heavy 3D binaries out of your game's Git history. Simply declare your Vault3D server host, model paths, and pinned revisions in a lightweight vault3d.toml manifest—Vault3D automatically resolves, verifies, and hydrates the required models into your project's v3d-assets/ folder on Git checkout, build, or CI runs.

---

## Architecture Overview

```text
┌─────────────────────────┐      MCP / Tool Calls       ┌──────────────────────────────┐
│  AI Agents (OpenCode,   │ ◄─────────────────────────► │       Rust Salvo Server      │
│  Blender bpy Pipelines) │   (Search, Lock, Commit)    │  • MCP Server (/mcp/v1)      │
└─────────────────────────┘                             │  • Standalone Sync Protocol  │
                                                        │  • REST API for React UI     │
┌─────────────────────────┐    Standalone Protocol      └───────┬──────────────┬───────┘
│    CLI / DCC Client     │ ◄───────────────────────────────────┘              │
│   (FastCDC + BLAKE3)    │                                                    │
└─────────────────────────┘                                                    │
                                                                               │
┌─────────────────────────┐         REST / JSON                                │
│     React Frontend      │ ◄──────────────────────────────────────────────────┤
│ (Three.js WebGPU Viewer)│ ◄────────── Presigned URLs (Direct Stream) ────────┤
└─────────────────────────┘                                                    ▼
                                                        ┌──────────────┐ ┌──────────────┐
                                                        │  PostgreSQL  │ │ Object Store │
                                                        │  (SeaORM +   │ │ (S3 / MinIO  │
                                                        │   pgvector)  │ │  Chunks/GLB) │
                                                        └──────────────┘ └──────────────┘
```

---

## Project Structure

```text
vault3d/
├── Cargo.toml                      # Rust workspace manifest
├── docker-compose.yml              # Local PostgreSQL (pgvector) + MinIO stack
├── crates/
│   ├── vault3d-core/               # Merkle DAG types, FastCDC chunker, BLAKE3 hasher, protocol DTOs
│   ├── vault3d-migration/          # SeaORM Rust migrations (pgvector, DAG tables, locks, chunk refs)
│   ├── vault3d-entity/             # Auto-generated SeaORM Entities, Models, ActiveModels & Relations
│   ├── vault3d-server/             # Salvo server: Sync Protocol, REST API, MCP server, ingestion worker
│   └── vault3d-cli/                # CLI (`v3d`) for init, add, edit, delete, push, pull, lock
└── web/                            # React + TypeScript + Vite frontend
    ├── package.json
    └── src/
        ├── api/                    # Typed client for Salvo REST endpoints
        ├── components/
        │   ├── Viewport3D.tsx      # React Three Fiber (WebGPURenderer) model & AI diff viewer
        │   ├── CommitTree.tsx      # Visual commit & branch history graph (human vs. AI badges)
        │   └── LockBadge.tsx       # Real-time binary file lock indicator
        └── pages/
            ├── RepoBrowser.tsx     # Asset tree, semantic search bar, and metadata inspector
            └── AssetDetail.tsx     # Revision history, chunk deduplication stats, 3D preview
```

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend & Protocols** | Rust, `salvo`, `tokio`, `serde`, `postcard`, `rmcp` (Model Context Protocol) |
| **ORM & Migrations** | `sea-orm`, `sea-orm-migration`, `sea-orm-cli` |
| **Database & Vector Search** | PostgreSQL 16+, `pgvector` |
| **Chunking & Hashing** | `fastcdc`, `blake3`, `zstd` |
| **Blob & Chunk Storage** | `object_store` (MinIO, AWS S3, Cloudflare R2, Local FS) |
| **3D Ingestion Worker** | Headless Blender (`bpy`) / `gltf` crate for telemetry & thumbnail extraction |
| **Frontend** | React 19, TypeScript, Vite, Tailwind CSS, `@react-three/fiber`, `three/webgpu` |
| **CLI** | `clap`, `reqwest`, `redb` (local working-tree state), `indicatif` |

---

## AI Agent Integration (MCP)

Connect any MCP-compatible AI agent (such as **OpenCode**, **Claude Desktop**, or custom Python/Rust agent workflows) to your Salvo server:

### MCP Server Configuration

```json
{
  "mcpServers": {
    "vault3d": {
      "url": "http://localhost:8080/mcp/v1/sse",
      "headers": {
        "Authorization": "Bearer v3d_agent_token_here"
      }
    }
  }
}
```

### Available MCP Tools

| Tool Name | Mode | Description |
| :--- | :--- | :--- |
| `search_assets` | Read | Performs hybrid semantic (`pgvector`) + geometric (`JSONB` polycount, bounds, format) search across repositories. |
| `inspect_asset` | Read | Returns structured 3D metadata (materials, bone hierarchy, texture dependencies, presigned `.glb` preview URL) without downloading raw binaries. |
| `checkout_asset` | Write | Acquires a pessimistic lock and materializes the target 3D asset into the agent's local scratch workspace for modification. |
| `commit_asset` | Write | Chunks a newly generated or edited 3D file (`FastCDC` + `BLAKE3`), uploads missing chunks to S3/MinIO, and commits to an isolated `ai/*` branch with prompt/script provenance. |

---

## Standalone Model Access Protocol

Vault3D exposes a dedicated binary-aware protocol in **Salvo** (`/proto/v1/{repo}/...`) so CLI tools and DCC plugins never route large payloads through PostgreSQL:

| Method | Endpoint | Purpose |
| :--- | :--- | :--- |
| `GET` | `/proto/v1/{repo}/refs` | Discovers current branch heads and commit hashes. |
| `POST` | `/proto/v1/{repo}/negotiate` | Checks candidate `BLAKE3` chunk hashes via SeaORM; returns missing hashes + presigned upload URLs. |
| `PUT` | `/proto/v1/{repo}/chunks/{hash}` | Direct `zstd`-compressed chunk streaming fallback when presigned S3 URLs are disabled. |
| `POST` | `/proto/v1/{repo}/commits` | Records added, modified, or deleted paths in a new `Tree` + `AssetManifest` and atomically updates the branch ref (CAS) in a SeaORM transaction. |
| `POST` | `/proto/v1/{repo}/fetch` | Walks `want`/`have` commits in PostgreSQL and returns required manifests + presigned chunk download URLs. |
| `POST` | `/proto/v1/{repo}/locks` | Acquires or releases exclusive pessimistic file locks on binary paths. |

---

## Quick Start

### 1. Start PostgreSQL (`pgvector`) & MinIO

```bash
docker compose up -d postgres minio
```

### 2. Run SeaORM Migrations & Generate Entities

```bash
cp .env.example .env
# Configure DATABASE_URL, S3_ENDPOINT, S3_BUCKET, and optional EMBEDDING_API_URL

# Run SeaORM Rust migrations
cargo run -p vault3d-migration -- up

# (Optional) Regenerate SeaORM entities after schema changes
cargo install sea-orm-cli
sea-orm-cli generate entity \
  -u "$DATABASE_URL" \
  -o crates/vault3d-entity/src \
  --with-serde both
```

### 3. Start the Salvo Server & React Frontend

```bash
# Terminal 1: Start Rust Salvo backend
cargo run -p vault3d-server

# Terminal 2: Start React + Three.js WebGPU frontend
cd web
npm install
npm run dev
```

### 4. Use the CLI (`v3d`)

```bash
cargo install --path crates/vault3d-cli

v3d init
v3d remote add origin http://localhost:8080/proto/v1/studio/mecha-game

# Lock, add, edit, or delete 3D assets
v3d lock models/mech_rig.blend
v3d add models/mech_rig.blend textures/armor_albedo.exr
v3d rm models/legacy_crate.fbx
v3d commit -m "Update mech hydraulics and clean up legacy crate"

# Push changed chunks to object storage and update PostgreSQL DAG
v3d push origin main
```

---

## Garbage Collection

