# Geodineum

**Stateless-yet-stateful infrastructure for distributed, horizontally-scalable web systems.**

Geodineum is a modular ecosystem of independently-developed components that
snap together into high-throughput, multi-tenant, distributed applications: a
service mesh, a CMS substrate, a topology engine, a Rust template runtime, a
notification daemon, depending on which pieces you assemble. Three load-bearing
decisions hold it together: **zero local state** (any request can land on any
worker), **ValKey as the single source of truth** (one data plane for PHP, Rust,
and everything else), and **typed interface contracts between every layer**.

## Start here

**[Geodineum](https://github.com/geodineum/Geodineum)** is the installer and
orchestrator. One `install.sh` deploys the stack; every component declares its
wiring in a single `geodeploy.yaml` manifest and the orchestrator handles
deploy, ValKey ACL grants, systemd, logging, CLI, and backups.

```sh
git clone https://github.com/geodineum/Geodineum.git
cd Geodineum
sudo ./install.sh
```

Multi-node: several hosts share one ValKey brain over a private WireGuard VPN
and discover each other's services geometrically. Joining a constellation is
one flag-driven install.

## Components

| Component | What it is |
|---|---|
| [Geodineum](https://github.com/geodineum/Geodineum) | Installer, `geodineum` operator CLI, and the manifest contract. The front door. |
| [gNode](https://github.com/geodineum/gNode) | Rust daemon: geometric service discovery (capability vectors, O(1) spatial lookup), stream processing, Tera template rendering, signed extensions. ~23 MB RAM serves a whole host. |
| [gNode-CMS](https://github.com/geodineum/gNode-CMS) | The official CMS extension of gNode. |
| [gNode-Client](https://github.com/geodineum/gNode-Client) | Typed PHP client for gNode: ValKey streams, FCALL tiers, credential resolution. |
| [gCore](https://github.com/geodineum/gCore) | PHP manager-of-managers framework with typed interface contracts; runs inside WordPress or standalone. |
| [gCore-Contract](https://github.com/geodineum/gCore-Contract) | The contract layer: 12 typed premium-manager interfaces plus the base ModuleInterface. Stubs and Pro implementations both satisfy them; build your own against the same contracts. |
| [gTemplate](https://github.com/geodineum/gTemplate) | WordPress parent theme: phased bootstrap, tiered rendering, a filter-hook contract any child geometry can implement. |
| [gCube](https://github.com/geodineum/gCube) | Reference child theme: a CSS 3D cube with six faces as the site's navigation surface. |
| [Geodineum-COMMS](https://github.com/geodineum/Geodineum-COMMS) | Rust notification daemon: consumer-group reader from ValKey streams, dispatch via email / Telegram / SMS with backoff and archiving. |
| [Geodineum-BAK](https://github.com/geodineum/Geodineum-BAK) | Backup and log-rotation infrastructure. |
| [g_math](https://github.com/nierto/g_math) | Q64.64 fixed-point arithmetic crate: bit-identical results on every node, no IEEE 754 jitter. |
| [ValKey](https://github.com/valkey-io/valkey) | The shared backend everything coordinates through (external project, open-source Redis fork). |

Every component is its own repo with its own version and manifest. Interface
contracts decouple implementations: swap one in or out and no caller code
changes. gNode extensions are Ed25519-signed by the project; operators choose
whether unsigned extensions may load.

## Contributing

Look through the open issues of the component you care about and pick up work
from there; we do not curate good-first-issues. Fork, build, open a pull request; we review every PR.
Wire-contract changes can be proposed but face intense scrutiny.

## Status

Released: the Chapter 1 repositories are public, tagged `v0.1.x`. The
architecture backs production sites today; specific Pro packages and extensions
are in active development.

## License

MIT or Apache-2.0, at your option, across all components.
