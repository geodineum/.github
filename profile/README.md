# Geodineum

**Stateless-yet-stateful infrastructure for distributed, horizontally-scalable web systems.**

Geodineum is a modular ecosystem of independently-developed components that snap together to build high-throughput, multi-tenant, distributed applications. It's a service mesh, a CMS substrate, a topology
engine, a Rust template runtime, a notification daemon — depending on which components you assemble. The pieces share three load-bearing decisions: **zero local state**, **ValKey as the single source of
truth**, and **typed interface contracts** between every layer.

You can use Geodineum to build a single WordPress site at scale, a multi-tenant SaaS platform serving thousands of isolated tenants, a distributed services mesh where deployments discover each other
geometrically and share state, or a custom CMS that out-throughputs hand-tuned Laravel. The shape of what you build is up to you. The infrastructure underneath is the same.

---

## Core architectural decisions

### 1. Stateless processes, stateful platform

Every PHP process holds **zero mutable state between requests**. All persistence — sessions, topology data, service registrations, feature flags, template cache, ACL credentials, cross-site coordination —
lives in ValKey/Redis. A request can land on any worker; horizontal scaling is the default, not the goal.

### 2. ValKey as the shared backend

ValKey (the open-source Redis fork) is the data plane every component reads from and writes to. **Sub-millisecond cache reads, atomic Lua scripts cached in the engine, consumer-group streams for distributed
messaging, hash-tag routing for multi-tenant cluster isolation.** PHP, Rust daemons, and external services all coordinate through the same ValKey backend. No service-to-service direct calls. No private
databases. One source of truth.

### 3. Cached Lua scripts for throughput

State mutations happen atomically through **server-side Lua scripts** that are cached in ValKey's engine. A typical write (read + condition + update + invalidate dependent keys) is one network round-trip and
runs atomically inside ValKey. PHP never has to take a lock, never needs a transaction coordinator. **>10,000 ops/sec per node** is realistic; ValKey itself handles >100k ops/sec headroom.

### 4. Rust-based templating via Tera

For sites that need it, the gNode daemon (Rust) handles template rendering using the **Tera engine** — compiled templates, near-zero per-render cost, deterministic output. PHP composes the request; Rust
renders the response; ValKey caches the result. Sites that don't need this skip the daemon entirely and run pure PHP. The path is opt-in, not mandated.

### 5. Distributed service mesh via geometric topology

Services register themselves as points in a **23-dimensional capability space** (protocol, auth method, data sensitivity, latency class, throughput tier, etc.). Other services discover them by capability
vector, not by string-matched config. Discovery is **O(1) spatial hash lookup**, deterministic across cluster nodes, and isolated per environment (testing/staging/acceptance/production). Multiple Geodineum
deployments can interconnect into a single mesh and share state through ValKey replication or federation.

### 6. Typed interface contracts between every layer

Every component implements a named interface. `gCore-Contract` ships 10 typed `*Interface.php` files that Pro and Stub implementations both satisfy. `ModuleInterface` is the contract every manager implements
(`getInstance()` → `initialize()` → operations → `shutdown()`). gNode commands have versioned schemas. Apt managers are swappable: install `geodineum/gcore-template` and the contract is now backed by the
Pro Tera implementation; remove it and the Stub takes over. **No caller code changes.**

---

## What this lets you build

The architecture composes into several distinct system shapes. Each is a real combination of components, not a hypothetical:

### Multi-tenant SaaS hosting

WordPressManager + SecurityManager + InstallManager + TopologyManager + BackupManager. Per-tenant ValKey key namespace via hash-tag routing (`{site_id}:*`); tenants run on dedicated cluster slot shards.
Per-tenant ACL credentials, per-tenant backups, per-tenant geometric service registration. Adding a tenant is one command, not a new server.

### High-throughput CMS

TemplateManager (Pro Tera) + CacheManager + StateManager + SEOManager + ManifestManager. **1k–5k req/sec** on a modest VM for cached pages, **100–500 req/sec** for fully-dynamic templated pages. Linear
horizontal scale-out because no node holds session state. Competitive with Symfony+Varnish but multi-tenant by default.

### Distributed services mesh

APIManager + TopologyManager (Pro) + CommsManager (Pro) + gNode-Client. Services register their capability vector once at startup; other services discover them by vector similarity, not URL. New services
auto-discovered the moment they register. Connect multiple deployments through replicated ValKey or stream federation; they become one mesh.

### SEO-tuned WordPress alternative

SEOManager (Pro, ~2000 LOC) + OptimizationManager (Pro) + AssetManager + CacheManager + ManifestManager. Structured data, sitemap, schema.org JSON-LD, critical CSS, lazy-load, Core-Web-Vitals tuning out of
the box. No WordPress-plugin zoo, no per-feature license, no per-site setup.

### AI-augmented content pipelines

InferenceManager (Pro, Ollama / OpenAI / local-model bridge) + TemplateManager + TranslateManager (Pro) + AnalyticsManager. Template substitution can include AI-generated fragments; same prompt + context
returns cached result for free via ValKey memoisation. Localisation on-the-fly. Analytics closes the feedback loop.

### Multi-channel notification systems

CommsManager + Geodineum-COMMS daemon (Rust). PHP XADDs messages to ValKey streams; the Rust daemon picks them up with consumer-groups, dispatches via email / Telegram / SMS, retries with exponential
backoff. PHP never blocks. Metrics recorded automatically.

### Bespoke combinations

The components are designed to be combined freely. Build a real-time analytics dashboard with TopologyManager + InferenceManager + AnalyticsManager. Build a backup-as-a-service offering with BackupManager +
StateManager + APIManager. Build a custom CMS framework that doesn't even use WordPress (gCore runs standalone — WordPress is one of four supported deployment shapes).

---

## Components

### Core infrastructure

| Component | Language | Role | Repo |
|---|---|---|---|
| **gNode** | Rust | Topology engine, 23D spatial-hash service discovery, stream processor, resilience primitives, Tera template rendering | [geodineum/gNode](https://github.com/geodineum/gNode) |
| **gNode-Client** | PHP | Typed stream-based client for gNode communication (ValKey XADD/XREADGROUP) | [geodineum/gNode-Client](https://github.com/geodineum/gNode-Client) |
| **gMath** | Rust | Q64.64 fixed-point arithmetic crate with 18 ULP-validated transcendentals (bit-identical results across all cluster nodes) | [nierto/gMath](https://github.com/nierto/gMath) |
| **ValKey** | C | In-memory storage + message broker (open-source Redis fork) | [valkey-io/valkey](https://github.com/valkey-io/valkey) |

### Framework layer

| Component | Language | Role | Repo |
|---|---|---|---|
| **gCore** | PHP | Manager-of-managers framework — 26 managers across 4 tiers (Foundational, Stub+Pro pair, Stub-only, Internal) with typed interface contracts |
[geodineum/gCore](https://github.com/geodineum/gCore) |
| **gCore-Contract** | PHP | Typed interfaces (`TemplateManagerInterface`, etc.) shared between Stub and Pro implementations | [geodineum/gCore-Contract](https://github.com/geodineum/gCore-Contract) |
| **gTemplate** | PHP | WordPress parent theme — 9-phase bootstrap, 3-tier rendering, filter-hook API | [geodineum/gTemplate](https://github.com/geodineum/gTemplate) |

### gCore Pro tier (independent repos, opt-in)

Each is its own repo with own `composer.json`. Compose into your project via `composer require geodineum/gcore-<name>`. Free-tier Stubs ship in gCore base for graceful degradation.

| Pro package | What the Pro tier adds | Repo |
|---|---|---|
| `gcore-template` | Tera engine rendering, form security primitives | [geodineum/gCore-Template](https://github.com/geodineum/gCore-Template) |
| `gcore-topology` | n-dim capability-vector service mesh | [geodineum/gCore-Topology](https://github.com/geodineum/gCore-Topology) |
| `gcore-seo` | Structured data, sitemap, schema.org, canonical handling | [geodineum/gCore-SEO](https://github.com/geodineum/gCore-SEO) |
| `gcore-inference` | LLM bridge (Ollama, OpenAI, local models) | [geodineum/gCore-Inference](https://github.com/geodineum/gCore-Inference) |
| `gcore-translate` | On-the-fly i18n with translation registry | [geodineum/gCore-Translate](https://github.com/geodineum/gCore-Translate) |
| `gcore-analytics` | Event tracking + cohort analysis | [geodineum/gCore-Analytics](https://github.com/geodineum/gCore-Analytics) |
| `gcore-manifest` | PWA manifest + service worker scaffolding | [geodineum/gCore-Manifest](https://github.com/geodineum/gCore-Manifest) |
| `gcore-comms` | Multi-channel send (queues to Geodineum-COMMS) | [geodineum/gCore-Comms](https://github.com/geodineum/gCore-Comms) |
| `gcore-metrics` | RUM + custom-metric pipeline | [geodineum/gCore-Metrics](https://github.com/geodineum/gCore-Metrics) |
| `gcore-optimization` | Critical CSS, lazy-load, deferred JS, build manifests | [geodineum/gCore-Optimization](https://github.com/geodineum/gCore-Optimization) |

### Theme layer (geometric WordPress)

| Theme | Geometry | Tech |
|---|---|---|
| **gCube** | CSS 3D cube, 6 faces | CSS transforms, GPU-accelerated |
| **gTesseract** | CSS 4D tesseract, 8 cells | CSS 4D projection |
| **gIris** | Twisted hex toroid, 6 panels | Three.js + GSAP |

These are reference themes. The parent (`gTemplate`) exposes a filter-hook contract — you can build any geometry by implementing it.

### Optional services

| Component | Role | Repo |
|---|---|---|
| **Geodineum-COMMS** | Rust notification daemon (email, Telegram, SMS) — consumer-group reader from ValKey streams, exponential-backoff retry, persistent message archive |
[geodineum/Geodineum-COMMS](https://github.com/geodineum/Geodineum-COMMS) |
| **Geodineum-BAK** | Backup and log-rotation infrastructure | [geodineum/Geodineum-BAK](https://github.com/geodineum/Geodineum-BAK) |
| **gShield** | Security templates and WAF rules | [geodineum/gShield](https://github.com/geodineum/gShield) |

---

## How it scales

| Property | Mechanism | Realistic at production scale |
|---|---|---|
| Horizontal scaling without session affinity | Zero local state; all persistence external | ✓ — implemented |
| Sub-ms cache operations | ValKey Lua scripts atomic inside the engine | ✓ — standard Redis perf |
| O(1) capability-based service discovery | gNode 23D spatial-hash bucket lookup | ✓ — verified <5ms p99 |
| Multi-tenant isolation | ValKey Cluster hash-tag `{tenant}:*` slot routing | ✓ — standard Cluster sharding |
| Bit-identical results across cluster nodes | Q64.64 fixed-point (no IEEE 754 jitter) | ✓ — ULP-validated |
| Distributed lock/circuit-breaker/idempotency | 13 ValKey functions implementing standard patterns | ✓ — production-ready |

### gNode performance profile

| Metric | Value |
|---|---|
| Memory footprint | ~23 MB RAM |
| CPU at idle | <1% |
| Throughput | >10,000 ops/sec (batch mode) |
| Latency p50 / p95 / p99 | 5ms / 15ms / 30ms |
| Connection pool reuse | 99.7% |
| Service discovery | O(1) spatial hash lookup |
| Cycle detection (DAG enforcement) | O(1) Z-coordinate comparison |

A single gNode daemon serves all sites on a host from a ~23MB process. Adding a tenant is one command — not a new server.

---

## Modularity — what does that actually mean here

Geodineum treats *every* component as an independently developed and deployed unit. Concretely:

- **Each component is its own git repo** with its own dependency manifest (composer.json or Cargo.toml).
- **Each component has its own version, its own release cadence, its own changelog.** Pulling a fresh Pro package is a `composer update <package>` away.
- **Interface contracts decouple implementations.** Swap `Stub` for `Pro` via composer; no application code changes. Build your own implementation against the published interface and slot it in.
- **gCore's ExtensionResolver routes through interfaces.** When you call `$gCore->getService('TemplateManager')`, the resolver picks the most capable implementation present (Pro if installed, Stub
otherwise). Your code consumes the interface, not the implementation.
- **gNode's extension system** uses compile-time discovery via `build.rs` — any signed extension repo dropped under the Pro tree gets included in the daemon build. The daemon doesn't change; the extension
layer does.
- **The installer is itself a component** (this repo) with its own version. Re-running it re-pulls every component to the right version and re-asserts every permission invariant.
- **Bootstrap is hierarchical**: gCore's bootstrap-loader reads `/etc/geodineum/bootstrap.env` for ecosystem-level config, then per-site config from ValKey. Each layer reads what it needs and ignores the
rest.

If you're a developer wanting to extend Geodineum: build a new Pro package against the interface contract, publish it to your own repo, `composer require` it. Want to write a new theme? Implement the
gTemplate filter-hook contract. Want to plug in a new notification channel? COMMS reads from ValKey streams; write a daemon that consumes the same stream pattern.

---

## Communication model

### Unified stream architecture

All gNode communication flows through ValKey streams with consumer groups:

Client ──XADD──▶ {site_id}:gnode:unified:{env} ──XREADGROUP──▶ gNode Daemon
        ◀──XADD── {site_id}:gnode:unified:{env} ◀──XADD──────┘

Three streams per site:

- **Unified** `{site_id}:gnode:unified:{env}` — bidirectional command/response, one per DTAP environment
- **Health** `{site_id}:gnode:health` — high-frequency load metrics
- **Broadcast** `{namespace}:gnode:broadcast:global` — pub-sub announcements

### Execution tiers

Commands resolve through three execution tiers, preferring the most efficient:

1. **FCALL** — pre-loaded Lua functions in ValKey (atomic, replicated, fastest)
2. **EVAL** — inline Lua scripts (server-side, fallback)
3. **Rust direct** — connection-pooled call to gNode daemon (when ValKey can't compute it)

### DTAP environment isolation

Each site can have **testing**, **staging**, **acceptance**, and **production** environments simultaneously. Each gets its own unified stream. Services move between environments without restarting anything.

### Multi-tenant security

- **Per-site ACL users**: `gnode_client_{site_id}` with keyspace-restricted ValKey ACL (`~{site_id}:*`)
- **Daemon user**: `gnode_daemon` with `+@all -@dangerous` (no ACL/SHUTDOWN/CONFIG access)
- **Hash-tag isolation**: `{site_id}` prefix ensures ValKey Cluster slot locality
- **Credential separation**: daemon password 0640 gnode-only, client passwords 0640 www-data-readable for the matching site
- **PHP access**: www-data can read only the password file for its own site, not daemon or admin credentials

---

## Quick start

```bash
git clone https://github.com/geodineum/Geodineum.git
cd Geodineum
sudo ./install.sh

The installer detects your system, walks an interactive wizard, and deploys the stack. Re-runs are idempotent — every step detects "already done" and skips cleanly.

Installation profiles

sudo ./install.sh --profile minimal    # Theme + framework, no daemon
sudo ./install.sh --profile standard   # Full stack with real-time rendering
sudo ./install.sh --profile full       # Everything + premium + notifications

Deploy a site (any geometry)

sudo ./install.sh --profile standard \
--site mysite.com \
--theme gcube \
--env production

One command handles: database, WordPress, Apache vhost with security headers + mod_security, SSL via certbot, ValKey ACL provisioning, gCore MU-plugin, theme symlinks, gNode service registration, permission
hardening (640/750), firewall opening (UFW), DNS reachability check.

---
Build your own component

A custom theme (geometric WordPress)

The parent-child contract is exposed via WordPress filters:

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

Add an index.php with your geometry HTML, deploy with --theme mytheme --theme-path /path/to/mytheme.

A custom gCore manager (Pro package)

namespace MyOrg\MyManager;

use gCore\Contract\Premium\TopologyManagerInterface;

class MyManagerPro implements TopologyManagerInterface
{
    public static function getInstance(): self { /* singleton */ }
    public function initialize(array $config = []): void { /* ... */ }
    // implement the contract
}

Ship as its own repo with composer.json registering the autoload. composer require myorg/my-manager in any gCore deployment swaps your implementation in. gCore's ExtensionResolver routes calls through your
class automatically.

A custom gNode extension

Drop a signed extension repo under the daemon's Pro tree. build.rs discovers it at compile time and inlines the Rust handlers + Lua functions. The daemon ships with your extension's commands available via
FCALL.

---
Requirements

- PHP 8.x with extensions: redis, json, mbstring, yaml
- Apache2 (nginx supported via custom config)
- MySQL 5.7+ / MariaDB 10.3+
- WordPress 5.2+ (when WP is part of your stack — otherwise gCore runs standalone)
- ValKey 7.2+ (for server.* Lua API + functions)
- Rust 1.56+ (to build gNode daemon)
- Linux Ubuntu 22.04+, Debian 11+ (recommended)

---
License

MIT — all components.

---
Status

Geodineum is pre-launch, currently in Chapter 1 stabilisation. The architecture is settled; specific Pro packages and extensions are in active development. The remediation branch remediation/ch1-deep is the
canonical pre-launch state. The framework backs production sites today.

If you're evaluating whether to build on Geodineum: read gCore-CAPABILITY-SUMMARY.md in the gCore repo. It's an honest factual account of what the components do, what's solid, and what's still mid-refactor.
The architectural primitives are good. The implementation is in active iteration.

For installation help, issue reports, or to contribute: https://github.com/geodineum.
