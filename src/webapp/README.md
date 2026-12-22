# Vault3D Portal (portal/)

The web interface, multi-tenant control plane, and admin dashboard sub-project of Vault3D, built with the Grit Framework (Go + Next.js).
While the core Rust engine (crates/vault3d-server) handles high-throughput FastCDC binary chunking, BLAKE3 verification, and /mcp/v1 AI agent protocols, Vault3D Portal provides the human-facing web interface, organization/project management, Role-Based Access Control (RBAC), scoped API/MCP token issuance, and interactive Three.js (WebGPURenderer) 3D diff viewer.

## Responsibilities Within Vault3D


Responsibility	Handled By	Details
Web UI & 3D Asset Browser
	apps/web (Next.js)	Browse personal (u/{user}) and organization (o/{org}/{project}) repositories, filter by AssetCategory, and inspect 3D models via Three.js WebGPURenderer.
Admin & Quota Dashboard
	apps/admin (Grit Admin)	Filament-style administrative UI for managing tenants, storage quotas (org_{uuid} / usr_{uuid}), audit logs, and system health.
Control Plane API
	apps/api (Go Gin + GORM)	User authentication (2FA / OAuth), Organization & Project grouping, RBAC member policies, and issuing scoped CLI / MCP tokens.
Shared Type Contracts
	packages/shared (grit sync)	Auto-generates TypeScript types and Zod validation schemas directly from Go GORM structs.

Responsibilities Within Vault3D匯出到試算表

## Sub-Project Structure

text
portal/
├── .grit/                          # Grit CLI state & code-generation metadata
├── package.json                    # pnpm workspace root
├── turbo.json                      # Turborepo task pipeline
├── apps/
│   ├── api/                        # Grit Go Backend (Gin + GORM)
│   │   ├── cmd/
│   │   │   ├── server/             # HTTP API server (:8000)
│   │   │   ├── migrate/            # GORM schema migrations (Control Plane tables)
│   │   │   └── seed/               # Development seed data (orgs, roles, sample projects)
│   │   └── internal/
│   │       ├── config/             # Environment & JWT/S3/Rust-Engine config
│   │       ├── models/             # Organization, Project, Member, ApiToken models
│   │       ├── handlers/           # REST controllers & presigned URL brokers
│   │       ├── services/           # Quota calculation, RBAC resolution, Rust RPC client
│   │       ├── middleware/         # Auth, Tenant/Org context, Rate limiting
│   │       └── jobs/               # Asynq background workers (notifications, quota sync)
│   ├── web/                        # Next.js 3D Asset Portal (:3000)
│   │   └── src/
│   │       ├── app/                # App Router (/u/[user], /o/[org]/[project])
│   │       ├── components/
│   │       │   ├── viewport/       # Three.js WebGPURenderer & TSL split-diff viewer
│   │       │   ├── assets/         # Category tabs, path tree, lock badges
│   │       │   └── rbac/           # Member invite & MCP token generator modals
│   │       └── lib/                # API client & Rust Salvo presigned stream helpers
│   └── admin/                      # Grit Admin Panel (:3001)
└── packages/
    └── shared/                     # Synced Zod schemas & TypeScript types (`grit sync`)
請謹慎使用程式碼。

Integration with the Rust Core (crates/*)

Both Vault3D Portal (Go) and Vault3D Server (Rust Salvo) connect to the same PostgreSQL 16 (pgvector) database and S3/MinIO object store:
• Table Ownership Boundary:
	• Go (GORM): Owns user accounts, sessions, organizations, projects, organization_members, project_members, and api_tokens.
	• Rust (SeaORM): Owns repositories, commits, trees, asset_manifests, asset_paths, chunks, file_locks, and asset_embeddings (pgvector).
	• Rule: Go reads asset_paths and commits for UI rendering and quota aggregation, while Rust validates api_tokens and RBAC memberships when serving /proto/v1 and /mcp/v1.
• Direct 3D Model Streaming:
	• When a user opens a model in apps/web, the Next.js viewer requests a short-lived presigned .glb preview URL and streams geometry directly from S3/MinIO—never routing heavy 3D binaries through Go or Next.js.

Quick Start (Sub-Project Development)


Prerequisites

• Go 1.23+ & Grit CLI (go install github.com/MUKE-coder/grit/v3/cmd/grit@latest)
• Node.js 20+ & pnpm 9+
• Running PostgreSQL 16, MinIO, and Redis from the root docker-compose.yml

1. Install Dependencies & Configure Environment

bash
# From the repository root, start shared infrastructure
docker compose up -d postgres minio redis

# Enter the portal sub-project
cd portal
cp .env.example .env
# Ensure DATABASE_URL, REDIS_URL, S3_ENDPOINT, and VAULT3D_RUST_ENGINE_URL match root .env

pnpm install
請謹慎使用程式碼。

2. Run Migrations & Sync Types

bash
# Apply Grit control-plane migrations
go run ./apps/api/cmd/migrate

# (Optional) Seed default admin user, sample organization, and roles
go run ./apps/api/cmd/seed

# Sync Go GORM models to packages/shared TypeScript & Zod schemas
grit sync
請謹慎使用程式碼。

3. Start Portal Services

bash
# Terminal 1: Start Grit Go API (:8000)
grit start server

# Terminal 2: Start Next.js Web Portal (:3000) & Admin Dashboard (:3001)
grit start client
請謹慎使用程式碼。

Adding New Control-Plane Resources

Use the Grit CLI inside portal/ to scaffold full-stack CRUD resources (Go model, service, handler, admin resource, and Next.js hooks) while maintaining shared type safety:
bash
# Example: Scaffold a Webhook resource for project commit notifications
grit generate resource ProjectWebhook \
  --fields "project_id:uuid,url:string,secret:string,events:json,active:bool"

# Regenerate Zod schemas & TypeScript types in packages/shared
grit sync
請謹慎使用程式碼。

Related Documentation

• Root Project Overview — Full Vault3D architecture, Rust CLI (v3d), and MCP setup
• Storage & Access Path Specification — Physical tenant isolation (org_{uuid} / usr_{uuid}) and logical path rules
• Repository Agent Guidelines — Coding standards and cross-language boundaries
