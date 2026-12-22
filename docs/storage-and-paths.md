Storage & Access Path Specification (docs/storage-and-paths.md)

Version: 1.0
Applies To: vault3d-core, vault3d-server, vault3d-migration, vault3d-cli, web/

1. Core Design Principles

To support multi-user/multi-organization isolation alongside flexible 3D asset categorization without duplicating multi-gigabyte binary payloads, Vault3D enforces a Two-Layer Storage Separation:
1. Physical Object Storage (S3 / MinIO / Local FS): Strictly partitioned by Tenant Boundary (User or Organization) and flattened by BLAKE3 Chunk Hash. Physical storage never mirrors logical folders or asset categories.
2. Logical Metadata & Access Layer (PostgreSQL + SeaORM): Manages Namespaces (Personal vs. Organization), Standardized Asset Categories (Model, Texture, Rig, etc.), and Normalized Logical Paths (characters/hero/mech.blend).
Why this matters: Renaming folders, moving assets across directories, or reclassifying a .blend file from Model to Rig requires zero object copies, zero S3 moves, and zero re-uploads.

2. Physical Object Storage Layout (object_store)

All binary chunks (FastCDC + zstd) and generated web previews (.glb, .webp thumbnails) are stored under a deterministic, tenant-isolated key layout.

2.1 Bucket & Prefix Structure

text
s3://vault3d-data/
├── tenants/
│   ├── org_{org_uuid}/                  # Organization-scoped shared chunk pool
│   │   ├── chunks/
│   │   │   └── {h[0..2]}/{h[2..4]}/{blake3_hash}.zst
│   │   └── previews/
│   │       └── {manifest_hash}/
│   │           ├── preview.glb          # Web-optimized Three.js preview
│   │           └── thumb_{angle}.webp   # Multi-angle renders for UI & pgvector
│   └── usr_{user_uuid}/                 # Personal user workspace chunk pool
│       ├── chunks/
│       │   └── {h[0..2]}/{h[2..4]}/{blake3_hash}.zst
│       └── previews/
│           └── {manifest_hash}/
│               ├── preview.glb
│               └── thumb_{angle}.webp
請謹慎使用程式碼。

2.2 Physical Storage Invariants

• Cross-Tenant Isolation: Chunks are deduplicated across all projects within the same org_{org_uuid} or usr_{user_uuid}, never across different tenants.
• Hash Sharding: Two-level hex prefixing ({h[0..2]}/{h[2..4]}/) prevents S3/MinIO partition hotspots under high concurrency.
• Zero PostgreSQL Blobs: Raw chunks and .glb previews are never stored in PostgreSQL BYTEA columns. Salvo issues short-lived presigned URLs scoped to the verified tenant prefix.

3. Logical Namespace & URL Access Paths

Every repository lives inside a Namespace that identifies whether it belongs to an individual user or an organization project.

3.1 Namespace Hierarchy


Workspace Type	Namespace Pattern	Example	Use Case
Personal Workspace
	u/{username}	u/alex	Private sandboxes, personal sculpts, individual asset libraries.
Organization Project
	o/{org_slug}/{project_slug}	o/baryon-studio/mecha-game	Multi-user production teams, RBAC permissions, AI agent pipelines.

3.1 Namespace Hierarchy匯出到試算表

3.2 Protocol & API Endpoint Routing

All standalone sync endpoints (/proto/v1), REST endpoints (/api/v1), and MCP tools (/mcp/v1) resolve resources through the canonical namespace path:
text
# Personal Repository Sync
/proto/v1/u/{username}/{repo}/refs
/proto/v1/u/{username}/{repo}/negotiate
/proto/v1/u/{username}/{repo}/commits

# Organization Project Repository Sync
/proto/v1/o/{org_slug}/{project_slug}/{repo}/refs
/proto/v1/o/{org_slug}/{project_slug}/{repo}/negotiate
/proto/v1/o/{org_slug}/{project_slug}/{repo}/commits
請謹慎使用程式碼。

3.3 Human-Readable Web UI Routes (web/)

text
https://vault.example.com/u/{username}/{repo}/tree/{branch}/{logical_path}
https://vault.example.com/o/{org_slug}/{project_slug}/{repo}/tree/{branch}/{logical_path}
請謹慎使用程式碼。

4. Asset Categorization & Internal Path Management

To prevent inconsistent folder naming across teams (e.g., tex/ vs. Textures/ vs. maps/) while preserving familiar directory trees on disk, Vault3D tracks both a strict system AssetCategory and a normalized logical_path.

4.1 Standardized AssetCategory Enum

Every committed AssetManifest is classified into one of the following system categories:

Category (asset_category)	Typical File Extensions	Ingestion / Detection Rule
model
	.blend, .fbx, .glb, .gltf, .obj, .usd, .usda, .usdc, .stl	Default for static/hero meshes without armatures.
rig
	.blend, .fbx, .glb, .usd	Auto-promoted from model when headless Blender detects an Armature/Skeleton.
animation
	.fbx, .bvh, .glb, .blend, .usd	Detected when file contains animation actions/clips without primary mesh geometry.
texture
	.exr, .png, .jpg, .tga, .tif, .ktx2, .dds	Standard 2D/HDR image maps (albedo, normal, roughness, displacement).
material
	.mat, .mtlx, .sbsar, .sbs	Procedural materials, MaterialX graphs, and Substance archives.
scene
	.blend, .usd, .usda, .gltf	Multi-asset composition scenes referencing sub-assets.
hdri
	.hdr, .exr	Equirectangular environment lighting maps (tagged via aspect ratio / metadata).
other
	Any uncategorized asset	Fallback category for custom engine data or docs.

4.1 Standardized AssetCategory Enum匯出到試算表
(Users and AI agents may explicitly override the auto-detected asset_category during v3d add or commit_asset.)

4.2 Logical Path Normalization Rules

All logical_path values stored in PostgreSQL (tree_entries and asset_paths) must pass strict validation in vault3d-core before commit:
1. POSIX Separators Only: Convert Windows backslashes (\) to forward slashes (/) on the client.
2. Relative Paths Only: Must not begin with / or drive letters (C:).
3. No Traversal or Empty Segments: Reject paths containing ., .., consecutive slashes (//), or trailing slashes (/).
4. Case-Preserving, Case-Insensitive Collision Check: Store exact casing (Characters/Hero/Mech.blend), but enforce a unique index on LOWER(logical_path) per (repo_id, branch) to prevent cross-platform checkout collisions between Linux and Windows/macOS clients.

5. PostgreSQL Indexing Schema (SeaORM)

To allow instant filtering by User/Owner, Asset Category, and Folder Hierarchy without recursively walking Merkle trees on every request, Vault3D maintains a materialized asset_paths projection per active branch:
sql
CREATE TYPE asset_category AS ENUM (
    'model', 'rig', 'animation', 'texture', 'material', 'scene', 'hdri', 'other'
);

CREATE TABLE asset_paths (
    id              UUID PRIMARY KEY,
    tenant_key      VARCHAR(64) NOT NULL,       -- 'org_{uuid}' or 'usr_{uuid}'
    repo_id         UUID NOT NULL REFERENCES repositories(id) ON DELETE CASCADE,
    branch          VARCHAR(255) NOT NULL,      -- e.g., 'main' or 'ai/agent-01/task'
    logical_path    TEXT NOT NULL,              -- 'characters/hero/mech_rig.blend'
    dir_path        TEXT NOT NULL,              -- 'characters/hero' ('' for root)
    file_name       TEXT NOT NULL,              -- 'mech_rig.blend'
    category        asset_category NOT NULL,    -- Standardized asset classification
    manifest_hash   VARCHAR(64) NOT NULL,       -- BLAKE3 hash of AssetManifest
    created_by      UUID NOT NULL,              -- Human user ID or AI agent ID
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 1. Enforce unique case-insensitive paths per repo & branch
CREATE UNIQUE INDEX idx_asset_paths_unique_ci
    ON asset_paths (repo_id, branch, LOWER(logical_path));

-- 2. Fast single-folder directory listing (React sidebar & CLI)
CREATE INDEX idx_asset_paths_dir_lookup
    ON asset_paths (repo_id, branch, dir_path);

-- 3. Fast category filtering across entire repo or prefix (UI filter & MCP search)
CREATE INDEX idx_asset_paths_category
    ON asset_paths (repo_id, branch, category);

-- 4. Fast subtree / prefix search ('characters/hero/%')
CREATE INDEX idx_asset_paths_prefix
    ON asset_paths (repo_id, branch, logical_path text_pattern_ops);
請謹慎使用程式碼。

6. Access Control & Path-Level Security


6.1 Authorization Evaluation Order (AuthzHoop)

Every incoming request to /proto/v1, /api/v1, or /mcp/v1 passes through Salvo's authorization middleware in four steps:
1. Token Resolution: Validate Bearer token against api_tokens (token_hash, expires_at, revoked_at).
2. Namespace & Tenant Check: Verify the caller holds membership (owner, admin, artist, ai_agent, or viewer) in the target u/{username} or o/{org_slug}/{project_slug}.
3. Branch & Path Scope Check:
	• If the token specifies allowed_branch_prefix (e.g., ai/blender-agent/*), reject writes to any non-matching branch (such as main).
	• If the token specifies allowed_path_prefix (e.g., props/exterior/*), reject mutations or locks outside that directory prefix.
4. Tenant-Scoped Chunk Guard: When negotiate or fetch requests presigned S3 URLs, Salvo verifies that every requested blake3_hash is registered under the caller's tenant_key (org_{id} or usr_{id}).

6.2 Pessimistic File Locking

Binary locks in file_locks are keyed by (repo_id, branch, LOWER(logical_path)):
• Acquiring a lock on characters/hero/mech_rig.blend prevents other users or AI agents from pushing commits that modify or delete that path on the same branch until unlocked or expired.
• Moving or renaming a locked file (v3d mv) requires holding the lock on the source path and transfers the lock atomically to the destination path.

7. Declarative Game Repo Hydration (vault3d.toml)
