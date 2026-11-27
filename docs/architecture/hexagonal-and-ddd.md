---
id: hexagonal-and-ddd
layer: warm
domain: architecture
scope: [gravity-workshop, gravity, gravity-architect, gravity-workflow, gravity-metrics]
ssot: true
depends_on: [ecosystem-topology]
files:
  - docs/architecture/ecosystem-topology.md
  - templates/repo-standard.md
  - ../gravity/shared/gravity_shared/signal_bus.py
  - ../gravity/plugin/config/module.json
  - ../gravity/plugin/dashboard/providers/spi.py
  - ../gravity-architect/plugin/config/module.json
  - ../gravity-workflow/plugin/config/module.json
  - ../gravity-metrics/plugin/config/module.json
---

# Architecture Hexagonale & DDD Pragmatique

Cartographie Domain-Driven Design (DDD) et Ports & Adapters de l'écosystème Gravity, cadrée par `KISS` et `YAGNI`.
**Hors-périmètre :** topologie et versions des dépôts ([ecosystem-topology.md](ecosystem-topology.md)), détails de stockage `$GRAVITY_HOME` ([storage-and-signals.md](../contracts/storage-and-signals.md)).

## Bounded Contexts & Langage ubiquitaire

| Contexte borné | Dépôt | Responsabilité métier exclusive |
|---|---|---|
| **Core** | `../gravity` | Registre `module.json`, hôte MCP/SPI-1, `$GRAVITY_HOME`, SSOT `gravity_shared` |
| **Architect** | `../gravity-architect` | Suivi RO multi-dépôts, delta Hot/Cold, veilles, planification `wave_plan_v1` |
| **Workflow** | `../gravity-workflow` | Garde-fous hooks (`PreToolUse`/`Stop`), profil `evo`, exécution worktrees/Swarm |
| **Metrics** | `../gravity-metrics` | Parsing transcripts, arbre agents, coûts USD, émission signaux `SPI-3` |
| **Atelier** *(privé)* | `gravity-workshop` | Conception transverse (`specs/`, `tasks/`, `docs/`), pilotage RO des 4 produits |

- **Langage ubiquitaire :** *Module* (`config/module.json` v1), *Atelier* (`projects.json` + `ECOSYSTEM.md`), *Vague / Lot* (`wave_plan_v1` / `TASK-*`), *Signal* (`signal_v1`), *Snapshot / Delta* (collecte RO Hot/Cold), *Capture Policy* (`capture_policy` `SPI-2`).

## Shared Kernel & Hexagone (Ports / Adapteurs)

- **Shared Kernel (`SPI-4`) :** `../gravity/shared/gravity_shared/` (`atomic_io`, `file_lock`, `path_safety`, `hook_runtime`, `installer_core`, `validator_core`, `transcript_reader`, `signal_bus`) projeté en RO vers `*/plugin/_shared/` (`sync_shared.py --check`, SHA-256).
- **Ports entrants / sortants (`SPI-1..3` & contrats) :** `config/module.json`, `scripts/dashboard_provider.py` (`SPI-1`), `capture_policy` (`SPI-2`), enveloppe `signal_v1` (`SPI-3`), `wave_plan_v1`.
- **Adapteurs primaires (entrants) :** CLI (`init_env.py`, `cli.py`, `sync_tracking.py`), serveur MCP (`mcp/server.py`), hooks Antigravity (`hooks/*.py`).
- **Adapteurs secondaires (sortants) :** persistance atomique `$GRAVITY_HOME/<mod>/`, fichiers JSONL / transcripts `$ANTIGRAVITY_BRAIN_DIR`, `git worktree`.

## Règle de proportionnalité KISS / YAGNI

| Situation | Décision architecturale |
|---|---|
| **Domaine riche, multi-adapteurs I/O (CLI + MCP + hooks) ou frontière `SPI`/JSON** | Isoler domaine pur, ports/contrats explicites et adapteurs I/O découplés |
| **Script utilitaire linéaire, wrapper mince ou helper mono-usage** | Rester plat et direct : zéro interface ou repository spéculatif sans besoin avéré |
