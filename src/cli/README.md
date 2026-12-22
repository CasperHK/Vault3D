# v3d-cli — Vault3D Command-Line Interface & Package Manager

The official Go CLI for Vault3D, built with Cobra and Viper for content-addressed 3D asset versioning and declarative game repository package hydration.
v3d connects local 3D artist workstations, headless DCC pipelines (Blender/Unreal/Godot), CI/CD runners, and Git game repositories to your Vault3D Rust Engine (/proto/v1) and Grit Web Portal (/api/v1).

## Core Capabilities

* 3D Asset Version Control: Familiar Git-like workflow (init, add, mv, rm, commit, push, pull) powered by FastCDC variable chunking, BLAKE3 content addressing, and zstd streaming compression.
* Declarative Game Repo Package Manager (vault3d.toml → v3d-assets/): Keep heavy 3D binaries out of your game's Git history. Declare remote Vault3D namespaces, asset paths, or AssetCategory filters in vault3d.toml and run v3d sync to deterministically hydrate v3d-assets/ on Git checkout, build, or CI runs.
* Pessimistic Binary File Locking: Server-enforced locks (v3d lock / v3d unlock) prevent unmergeable binary collisions on .blend, .fbx, .uasset, and .exr files.
* Cross-OS Path Hygiene & Machine-Readable Output: Enforces POSIX path normalization and cross-platform filename safety via pathologize, while supporting --json output across all commands for CI pipelines and AI agents.

## Architecture & Directory Structure

text
cli/
├── go.mod                          # Go module (spf13/cobra, spf13/viper, zeebo/blake3, klauspost/compress)
├── main.go                         # Entrypoint propagating cmd.Context() for cancellation & tracing
├── cmd/
│   ├── root.go                     # Root Cobra command, Viper env/config binding, global flags
│   ├── auth.go                     # `v3d login` / `v3d whoami` — Grit token authentication
│   ├── init.go                     # `v3d init` — initializes .v3d/ repo or vault3d.toml game manifest
│   ├── add.go                      # `v3d add` — stages files, runs FastCDC chunking & AssetCategory tagging
│   ├── mv.go                       # `v3d mv` / `v3d rm` — zero-copy logical path moves & deletions
│   ├── commit.go                   # `v3d commit` — builds Merkle Tree + AssetManifest snapshot
│   ├── push.go                     # `v3d push` — negotiates missing BLAKE3 chunks & uploads via S3 presigned URLs
│   ├── pull.go                     # `v3d pull` — fetches remote DAG commits & materializes working tree
│   ├── lock.go                     # `v3d lock` / `v3d unlock` / `v3d locks` — pessimistic binary leases
│   ├── link.go                     # `v3d link` — adds remote 3D assets or categories to vault3d.toml
│   ├── sync.go                     # `v3d sync` — hydrates v3d-assets/ from vault3d.toml / vault3d.lock
│   └── hooks.go                    # `v3d install-hooks` — installs Git post-checkout / post-merge sync hooks
└── internal/
    ├── chunker/                    # FastCDC (64 KiB avg) + BLAKE3 + zstd streaming (compatible with vault3d-core)
    ├── manifest/                   # vault3d.toml & vault3d.lock parser, freeze, and diff resolver
    ├── store/                      # Local BoltDB/SQLite staging index & global chunk cache (~/.cache/vault3d)
    └── client/                     # HTTP/2 client for Rust Salvo (/proto/v1) & Grit Portal (/api/v1)
請謹慎使用程式碼。

Installation


From Source (Go 1.23+)

bash
cd cli
go install .
請謹慎使用程式碼。

Verify Installation & Shell Completions

bash
v3d --version

# Generate shell completions via Cobra
v3d completion zsh > "${fpath[1]}/_v3d"   # Zsh
v3d completion bash > /etc/bash_completion.d/v3d   # Bash
請謹慎使用程式碼。

Configuration Precedence (Viper)

v3d resolves settings using standard cli.style precedence order (highest to lowest):
1. Command-line flags (e.g., --host, --token, --json)
2. Environment variables prefixed with V3D_ (e.g., V3D_HOST, V3D_TOKEN, V3D_CACHE_DIR)
3. Project manifest (./vault3d.toml or ./.v3d/config.toml)
4. Global user config (~/.config/vault3d/config.toml, populated via v3d login)

Usage Guide


1. Authenticate with Vault3D

bash
# Authenticate using a scoped CLI/MCP token issued from the Grit Web Portal
v3d login --host https://vault.example.com --token v3d_pat_xxxxxxxxxxxx
請謹慎使用程式碼。

2. Workflow A: 3D Asset Versioning (Artist / DCC Repository)

Use this workflow inside your dedicated 3D source asset repository (.blend, .exr, .sbsar, .fbx):
bash
# Initialize a new local Vault3D workspace
mkdir mecha-characters && cd mecha-characters
v3d init

# Link to an Organization Project repository (or personal workspace: u/alex/sculpts)
v3d remote add origin https://vault.example.com/proto/v1/o/baryon-studio/mecha-game/characters

# Acquire an exclusive binary lock before editing
v3d lock characters/hero/mech_rig.blend

# Stage assets with optional explicit AssetCategory override
v3d add characters/hero/mech_rig.blend --category rig
v3d add characters/hero/textures/armor_albedo.exr --category texture

# Commit snapshot locally and push only modified FastCDC chunks
v3d commit -m "Refine hydraulic elbow joints and 4K albedo"
v3d push origin main

# Release the binary lock
v3d unlock characters/hero/mech_rig.blend
請謹慎使用程式碼。

3. Workflow B: Game Repo Package Hydration (vault3d.toml → v3d-assets/)

Use this workflow inside your Git game repository (Bevy, Godot, Unreal, Unity) to keep binaries out of Git while automatically downloading version-pinned models into v3d-assets/:
bash
# 1. Link a specific 3D model or an entire AssetCategory from Vault3D
v3d link o/baryon-studio/mecha-game/characters/characters/hero/mech_rig.glb \
  --ref main \
  --dest v3d-assets/models/mech_rig.glb

v3d link o/baryon-studio/mecha-game/characters \
  --category texture \
  --prefix characters/hero/textures/ \
  --dest v3d-assets/textures/hero/

# 2. Hydrate ./v3d-assets/ from vault3d.toml (uses global BLAKE3 chunk cache)
v3d sync

# 3. Freeze floating branches to immutable commit hashes in vault3d.lock for reproducible builds
v3d sync --freeze

# 4. Install Git post-checkout & post-merge hooks so switching Git branches auto-updates v3d-assets/
v3d install-hooks
請謹慎使用程式碼。

Example vault3d.toml Committed in Your Game Repo

toml
[remote]
host = "https://vault.example.com"
namespace = "o/baryon-studio/mecha-game"
repo = "characters"

[output]
directory = "v3d-assets"

[[assets]]
path = "characters/hero/mech_rig.glb"
ref = "main"
dest = "models/mech_rig.glb"

[[assets]]
category = "texture"
path_prefix = "characters/hero/textures/"
ref = "main"
dest = "textures/hero/"
請謹慎使用程式碼。
(Ensure v3d-assets/ is added to your game repo's .gitignore, while vault3d.toml and vault3d.lock are committed to Git.)

Command Reference


Command	Description	Key Flags
v3d init
	Initialize a .v3d/ repository or vault3d.toml manifest	--game (creates vault3d.toml + .gitignore entry)
v3d add <paths...>
	Stage files, compute FastCDC chunks, and classify asset category	--category <model|rig|texture|material|scene|hdri>
v3d mv <src> <dst>
	Zero-copy logical path rename/move (transfers active locks)	--force
v3d rm <path>
	Remove asset path from the next Tree snapshot	--cached
v3d commit
	Create a new Merkle DAG Commit snapshot	-m, --message <msg>
v3d push [remote] [branch]
	Negotiate missing BLAKE3 hashes and upload chunks	--force, --no-presigned
v3d pull [remote] [branch]
	Fetch remote commits and materialize updated 3D files	--rebase
v3d lock <path>
	Acquire a pessimistic server-side lock on a binary file	--ttl <duration>
v3d unlock <path>
	Release an active binary file lock	--force (admin override)
v3d link <target>
	Add a remote model path or category rule to vault3d.toml	--ref, --category, --prefix, --dest
v3d sync
	Hydrate v3d-assets/ from vault3d.toml / vault3d.lock	--freeze, --offline-fallback, -q, --quiet
v3d install-hooks
	Install Git hooks for automatic v3d sync on checkout/merge	--uninstall

Command Reference匯出到試算表

Global Flags

• --host <url>: Override Vault3D server URL (V3D_HOST).
• --token <token>: Override Bearer authentication token (V3D_TOKEN).
• --json: Output structured JSON instead of human-formatted text (recommended for CI and AI agents).

Related Documentation

• Root Project Overview — Full Vault3D architecture (Rust Salvo + Grit Portal + Go CLI)
• Storage & Access Path Specification — Tenant isolation (org_{uuid} / usr_{uuid}), AssetCategory rules, and path normalization
• Grit Web Portal — Web UI, RBAC management, and Three.js WebGPURenderer viewer
