# Geodineum

Geometric topology for the spatial web.

Geodineum is an ecosystem of components that power spatially-navigated websites — 3D cubes, 4D tesseracts, twisted toroids, or any geometry you can imagine. Built on WordPress, backed by a Rust topology engine and ValKey for sub-millisecond rendering.

## Why Geodineum Exists

WordPress powers ~40% of the web. Most frameworks fight against it. Geodineum works *with* it — wrapping WordPress in a high-performance distributed service layer without replacing what already works. The result is that any WordPress developer can build a geometrically-navigated, real-time, multi-tenant application using tools they already know, while the hard infrastructure problems (service discovery, topology, deterministic math, stream processing) are solved once in Rust and shared across all sites.

The key architectural insight: **keep processes stateless, keep state in ValKey.** Every PHP request can land on any server, because all shared state — topology data, service registrations, session state, feature flags, template cache — lives in ValKey. The Rust daemon is a pure compute engine that reads from and writes to ValKey. Nothing is stored in process memory between requests.

## Architecture

```
Child Theme (gCube / gTesseract / gIris / yours)
  └── gTemplate-wp (parent theme — bootstrap, rendering, REST, integrations)
      └── gCore (PHP framework — 18 managers, multi-platform)
          └── gNode-Client (PHP library — ValKey streams + topology)
              └── ValKey (storage + message broker, port 47445)
                  └── gNode Daemon (Rust — topology engine, stream processor)
                      └── g_math (Rust crate — Q64.64 fixed-point, 18 transcendentals)
```

### Stateless-but-Stateful

Every layer above ValKey is stateless. State enters and exits through ValKey streams and keys:

- **PHP processes** have zero in-memory state between requests. They read topology results, render, and exit.
- **gNode daemon** is a compute engine. It reads commands from streams, computes (topology, distance, bucket keys), and writes results back. If the daemon restarts, it rediscovers service configs from YAML and rebuilds in-memory topology from ValKey.
- **ValKey** is the single source of truth: topology data, service registrations, health metrics, sessions, feature flags, ACL credentials.

This means you can run multiple PHP servers, multiple daemon instances, and even multiple ValKey replicas — all stateless at the application layer, all sharing the same data plane.

## Components

### Core Infrastructure

| Component | Language | What It Does | Repo |
|-----------|----------|--------------|------|
| **gNode** | Rust | Topology engine, service discovery, stream processor, resilience primitives | [geodineum/gNode](https://github.com/geodineum/gNode) |
| **gNode-Client** | PHP | Stream-based client for gNode communication (XADD/XREADGROUP) | [geodineum/gNode-Client](https://github.com/geodineum/gNode-Client) |
| **g_math** | Rust | Q64.64 fixed-point arithmetic crate with 18 ULP-validated transcendentals | [nierto/gMath](https://github.com/nierto/gMath) |
| **ValKey** | C | In-memory storage + message broker (Redis fork, open-source) | [valkey-io/valkey](https://github.com/valkey-io/valkey) |

### Framework Layer

| Component | Language | What It Does | Repo |
|-----------|----------|--------------|------|
| **gCore** | PHP | Manager-of-managers framework (SEO, analytics, security, PWA, optimization, inference, comms) | [geodineum/gCore](https://github.com/geodineum/gCore) |
| **gTemplate-wp** | PHP | WordPress parent theme — 9-phase bootstrap, 3-tier rendering, filter hook API | [geodineum/gTemplate](https://github.com/geodineum/gTemplate) |

### Theme Layer

| Theme | Geometry | Faces | Technology |
|-------|----------|-------|------------|
| **gCube** | CSS 3D cube | 6 | CSS transforms, GPU-accelerated |
| **gTesseract** | CSS 4D tesseract | 8 | CSS 4D projection |
| **gIris** | Twisted hex toroid | 6 | Three.js + GSAP |

### Optional Services

| Component | What It Does | Repo |
|-----------|--------------|------|
| **gNode-COMMS** | Notification daemon (email, Telegram, SMS) | [geodineum/gNode-COMMS](https://github.com/geodineum/gNode-COMMS) |
| **gShield** | Security templates and WAF rules | [geodineum/gShield](https://github.com/geodineum/gShield) |

---

## gNode: The Topology Engine

gNode is the computational backbone. It solves three problems that PHP cannot solve efficiently at scale:

### 1. O(1) Service Discovery via 23D Spatial Hash

Services register as points in a 23-dimensional capability space (protocol, auth method, domain, latency class, throughput tier, etc.). Discovery projects a query into the same space and finds matches via spatial hash lookup — **O(1) regardless of how many services exist.**

The 23 dimensions are organized in semantic layers:

| Layer | Dims | What It Encodes |
|-------|------|-----------------|
| Interface Identity | 0-3 | protocol, format, API version, stability |
| Access Control | 4-6 | clearance, auth method, data sensitivity |
| Service Scope | 7 | internal/partner/public |
| Functional Domain | 8-10 | primary domain, secondary, specialization |
| Performance Profile | 11-13 | throughput, latency, reliability |
| Workflow Context | 14-15 | pipeline stage, execution priority |
| Runtime State | 16 | current load (dynamic, used for z-score) |
| Classification | 17-18 | service tier, environment |
| Visual/Temporal | 19-22 | user coordinates, registration order (storage-only) |

### 2. DAG-as-Geometry (Cycle Impossibility)

gNode encodes directed acyclic graphs as spatial constraints. In a Z-monotonic topology, every edge requires `Z(source) > Z(target)`. This makes cycles **geometrically impossible** — not detected at runtime via O(V+E) DFS, but structurally prevented via O(1) coordinate comparison.

Use cases: service dependency ordering (boot order = Z-ascending), build systems, module loading, trust boundary enforcement.

### 3. Deterministic Fixed-Point Math via g_math

All geometric calculations use **Q64.64 fixed-point arithmetic** (i128 storage, i256 compute intermediates) via the [g_math](https://github.com/nierto/gMath) crate. This guarantees bit-identical results across all cluster nodes — no IEEE 754 non-determinism.

g_math provides:
- Q64.64 storage with Q128.128 compute tier (single rounding boundary at materialization)
- 18 ULP-validated transcendentals via FASC (Fixed Allocation Stack Computation)
- `FixedPoint`, `FixedVector`, `FixedMatrix` imperative types

The bucket key (76-char spatial hash string) is computed deterministically: `coordinate * grid_size -> to_int() -> format("%04d")` across 19 discovery dimensions. Same input on any node = same bucket = same discovery result.

### gNode Performance Profile

| Metric | Value |
|--------|-------|
| Memory footprint | ~23 MB RAM |
| CPU at idle | <1% |
| Throughput | >10,000 ops/sec (batch mode) |
| Latency p50 / p95 / p99 | 5ms / 15ms / 30ms |
| Connection pool reuse | 99.7% |
| Bucket utilization | 89% (1.12 avg services per bucket) |
| Service discovery | O(1) spatial hash lookup |
| Cycle detection | O(1) Z-coordinate comparison |
| Edge validation | O(1) constraint check |

### gNode Extension System

gNode uses compile-time extensions. Extensions are separate repos containing Rust handlers and/or Lua functions, discovered at build time by `build.rs` and inlined via `include!()`.

| Extension | Tier | What It Adds |
|-----------|------|--------------|
| [gNode-CMS](https://github.com/geodineum/gNode-CMS) | base (default) | Template rendering (Tera), content storage, asset bundling, format validation (22 commands) |
| [gNode-multi-topology-pro](https://github.com/geodineum/gNode-multi-topology-pro) | premium | Dependency graphs, topology registry, cross-topology queries (26 commands) |
| [gNode-message-broker-pro](https://github.com/geodineum/gNode-message-broker-pro) | premium | Endpoint translation, format detection/conversion, field mapping |
| [gNode-observability-pro](https://github.com/geodineum/gNode-observability-pro) | premium | Feature flags, A/B testing, W3C distributed tracing, sessions |

Base daemon: 73 commands, 22 Lua libraries, 217 functions. With all extensions: 122 commands, 30 libraries, 293 functions.

### Resilience Primitives

13 ValKey functions implementing production-grade distributed systems patterns — available to any service in the mesh:

- **Circuit breaker** — 3-state machine (closed/open/half-open) with sliding failure window
- **Idempotency** — request deduplication with distributed lock + cached result
- **Leader election** — SET NX EX with periodic lease renewal
- **Retry budget** — windowed failure counting, reject when budget exhausted
- **Cache stampede prevention** — XFetch probabilistic early expiration

---

## gCore: The PHP Framework

gCore is a manager-of-managers framework. Each manager handles one domain (SEO, analytics, security, cookie consent, PWA, optimization, state, templates, inference, comms, metrics, topology). Managers are registered at startup and run through lifecycle hooks.

**Multi-platform**: gCore runs on WordPress (as a must-use plugin), standalone PHP, or any platform that implements the integration interface.

**Tool-tier vs service-tier**: Tools are declared at deploy time in YAML — zero hot-path cost, zero ValKey calls per page load. Services are process-lifecycle components that actively process work. This distinction is the key to Geodineum's performance: most gCore managers are tool-tier (declared once, discovered via topology), not service-tier (running code on every request).

**gNode integration**: gCore uses gNode-Client to discover services by capability. PHP never registers services — the gNode daemon reads YAML configs and registers on behalf of all sites. PHP only *discovers* (one stream command) and *uses* (direct call or relay).

### gCore Premium Modules

14 premium modules extending the base framework:

analytics, comms, contracts, inference, inference-manager, manifest, metrics, optimization, seo, state, template, topology, translate, translate-manager

Free-tier stubs exist in gCore base for graceful degradation — the framework works without premium, just with reduced functionality.

---

## Communication Model

### Unified Stream Architecture

All gNode communication flows through ValKey streams using consumer groups:

```
Client ──XADD──▶ {site_id}:gnode:unified:{environment} ──XREADGROUP──▶ gNode Daemon
         ◀──XADD── {site_id}:gnode:unified:{environment} ◀──XADD──────┘
```

Three streams per site:
- **Unified** `{site_id}:gnode:unified:{env}` — bidirectional command/response (one per DTAP environment)
- **Health** `{site_id}:gnode:health` — high-frequency load metrics
- **Broadcast** `{namespace}:gnode:broadcast:global` — pub-sub announcements

### Execution Tiers

Commands resolve through three tiers:
1. **FCALL** (Lua functions in ValKey) — atomic, replicated, preferred path
2. **EVAL** (inline Lua) — server-side fallback
3. **Rust direct** — connection-pooled ultimate fallback

### DTAP Environment Isolation

Each site can have testing, staging, acceptance, and production environments. Each gets its own unified stream. Services can be moved between environments without restarting anything.

---

## Multi-Tenant Security

- **Per-site ACL users**: `gnode_client_{site_id}` with keyspace-restricted permissions (`~{site_id}:*`)
- **Daemon user**: `gnode_daemon` with `+@all -@dangerous` (no ACL/SHUTDOWN/CONFIG access)
- **Hash-tag isolation**: `{site_id}` prefix ensures cluster-slot locality
- **Credential separation**: daemon password (600, gnode-only), client passwords (640, www-data group readable)
- **PHP access**: www-data can read *only* the password file for its site, not daemon credentials or gNode code

---

## What This Unlocks

### Congruent Modular Systems

Any service that registers with a capability vector becomes discoverable by any other service in the mesh. You don't hard-code endpoints — you describe what you need, and gNode finds who can provide it. Services can be added, removed, or moved between servers without changing consumer code.

### WordPress at Scale

A single WordPress installation can serve multiple sites, each with its own isolated keyspace, ACL credentials, and DTAP environments. The gNode daemon serves all sites from a single ~23MB process. Adding a site is one command (`./scripts/onboard-service.sh`), not a new server.

### Zero Hot-Path Cost

Service registration happens once at daemon startup from YAML files. The daemon checks file mtimes every 120s; if nothing changed, the check is a no-op. Zero ValKey calls per page load for topology. PHP discovers services via a single stream command when needed — not on every request.

### Deterministic Distributed Computing

Q64.64 fixed-point arithmetic guarantees that `discover()` on node A returns the same services in the same order as on node B. No floating-point jitter, no rounding disagreements, no "works on my machine" topology differences. The spatial hash produces identical 76-character bucket keys on every node in the cluster.

---

## Quick Start

```bash
git clone https://github.com/geodineum/geodineum.git
cd geodineum
sudo ./install.sh
```

The installer walks you through choosing components and deploying a WordPress site.

### Installation Profiles

```bash
# Minimal — theme + framework, no daemon (free-tier mode)
sudo ./install.sh --profile minimal

# Standard — full stack with real-time rendering
sudo ./install.sh --profile standard

# Full — everything including premium modules and notifications
sudo ./install.sh --profile full
```

### Deploy a Site

```bash
sudo ./install.sh --profile standard \
  --site geodineum.com \
  --theme giris \
  --env production
```

This handles: database, WordPress, Apache vhost, SSL (certbot), ValKey ACL, gCore MU-plugin, theme symlinks, gNode registration, and permission hardening (640/750, no world-readable).

## Create Your Own Theme

1. Clone this repo and run the installer to get the stack
2. Create a new directory for your theme
3. Add `style.css` with `Template: gtemplate-wp`
4. Add `functions.php` with your filter hooks:

```php
<?php
// Identity
add_filter('gtemplate_theme_prefix', fn() => 'mytheme');
add_filter('gtemplate_rest_namespace', fn() => 'mytheme/v1');
add_filter('gtemplate_face_count', fn() => 6);
add_filter('gtemplate_face_label', fn() => 'panel');

// Assets — register your geometry CSS/JS
add_filter('gtemplate_styles', function ($styles) {
    $styles['mytheme-geo'] = [
        'src' => get_stylesheet_directory_uri() . '/assets/css/geometry.css',
        'deps' => [], 'ver' => '1.0.0',
    ];
    return $styles;
});
```

5. Add `index.php` with your geometry HTML
6. Deploy: `sudo ./install.sh --site mysite.com --theme mytheme --theme-path /path/to/mytheme`

## Filter Hook API

The parent-child theme contract:

| Filter | Default | Purpose |
|--------|---------|---------|
| `gtemplate_face_count` | 6 | Number of navigable faces |
| `gtemplate_face_label` | 'face' | UI label (face, cell, section, panel) |
| `gtemplate_customizer_face_prefix` | 'gtemplate_face' | DB key prefix |
| `gtemplate_rest_namespace` | 'gtemplate/v1' | REST API namespace |
| `gtemplate_theme_prefix` | 'gtemplate' | Function/option prefix |
| `gtemplate_content_sources` | [...] | Content type handlers |
| `gtemplate_styles` | [] | CSS files to enqueue |
| `gtemplate_scripts` | [] | JS files to enqueue |
| `gtemplate_demo_content` | [...] | Default demo content |
| `gtemplate_js_settings` | [...] | Data passed to JS |
| `gtemplate_dynamic_css` | '' | Custom CSS variables |

## Requirements

- PHP 8.x with extensions: redis, json, mbstring
- Apache2
- MySQL / MariaDB
- WordPress 5.2+
- ValKey 7.2+ (for `server.*` Lua API and functions)
- Rust 1.56+ (to build gNode daemon)
- Linux (Ubuntu 20.04+, Debian 11+)

## License

MIT
