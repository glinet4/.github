> [!WARNING]
> **Archived (2026-11-30).** The glinet4 project is no longer maintained, and this repository is read-only. For Home Assistant, use [HarvsG/ha-glinet4-integration](https://github.com/HarvsG/ha-glinet4-integration); for a Python client, use [gli4py](https://github.com/HarvsG/gli4py).

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/glinet4/branding/main/assets/dark_logo.png">
    <img alt="glinet4" src="https://raw.githubusercontent.com/glinet4/branding/main/assets/logo.png" width="320">
  </picture>
</p>

# glinet4

Local control of [GL.iNet](https://www.gl-inet.com/) routers (firmware 4.x) for Python and Home Assistant — a community project.

GL.iNet routers run OpenWRT and expose a local JSON-RPC API. `glinet4` wraps that API and brings the router into Home Assistant, plus tooling to discover and share each model's capabilities.

## Repositories

| Repo | What it is |
|---|---|
| **[glinet4](https://github.com/glinet4/glinet4)** | Async Python client for the GL.iNet 4.x JSON-RPC API. `pip install glinet4` |
| **[glinet4-ha](https://github.com/glinet4/glinet4-ha)** | Home Assistant integration (sensors, switches, device tracker, VPN, repairs). |
| **[glinet4-profiler](https://github.com/glinet4/glinet4-profiler)** | Local tool that captures and sanitises your router's API surface to share. `uvx glinet4-profiler` |
| **[glinet4-registry](https://github.com/glinet4/glinet4-registry)** | Community registry of per-model / per-firmware API capability profiles. |
| **[branding](https://github.com/glinet4/branding)** | Logo, icon, and Home Assistant brands assets. |

## About

`glinet4` began as a fork of [HarvsG/gli4py](https://github.com/HarvsG/gli4py) and [HarvsG/ha-glinet4-integration](https://github.com/HarvsG/ha-glinet4-integration), and has grown a much larger API surface and feature set. It ships under a distinct name and integration domain so it can be installed independently. The original projects (GPL-3.0) are gratefully acknowledged; each repo keeps a `NOTICE` with attribution.

Contributions welcome — see each repo's issues.
