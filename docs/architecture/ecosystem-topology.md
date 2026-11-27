---
id: ecosystem-topology
layer: warm
domain: architecture
scope: [gravity-workshop, gravity, gravity-architect, gravity-workflow, gravity-metrics]
ssot: true
depends_on: [docs-index]
files:
  - projects.json
  - docs/conception/04-arbitrage-architecture-depots.md
  - ../gravity/plugin/plugin.json
  - ../gravity/plugin/config/module.json
  - ../gravity-architect/plugin/plugin.json
  - ../gravity-architect/plugin/config/module.json
  - ../gravity-workflow/plugin/plugin.json
  - ../gravity-workflow/plugin/config/module.json
  - ../gravity-metrics/plugin/plugin.json
  - ../gravity-metrics/plugin/config/module.json
---

# Topologie de l'Écosystème Gravity (`DEC-ARCH-01`)

Vue système des 4 plugins 100 % stdlib Python 3.10+ et de l'atelier privé `gravity-workshop` (Option C2 retenue en M1).
**Hors-périmètre :** cartographie DDD/hexagonale ([hexagonal-and-ddd.md](hexagonal-and-ddd.md)), détails `module.json`/`SPI-1` ([module-registry-and-ui.md](module-registry-and-ui.md)) et cycle 4 phases ([lifecycle-4-phases.md](../workflows/lifecycle-4-phases.md)).

## Partition des 5 dépôts (`main` post-refonte `M1–M6`)

| Dépôt | Rôle principal | Version `main` | Interface / Socle |
|---|---|---|---|
| `../gravity` | Socle `$GRAVITY_HOME`, registre, MCP App `SPI-1`, SSOT `gravity_shared/` | `0.3.0` | `/gravity`, `gravity_dashboard`, `sync_shared.py` |
| `../gravity-architect` | Suivi multi-dépôts Hot/Cold, delta, veille, DAG vagues | `0.5.1` | `/gravity-architect`, `waves.py`, `atelier_status.py`, `SPI-1` |
| `../gravity-workflow` | Garde-fous `PreToolUse`, profil `evo`, worktrees Swarm | `0.4.0` | `/gravity-workflow`, `/caveman`, hooks, `SPI-1` |
| `../gravity-metrics` | Parsing transcripts, arbre agents, coûts USD, signaux `SPI-3` | `0.5.1` | `/gravity-metrics`, `scripts/cli.py`, `SPI-1` |
| `gravity-workshop` | Atelier privé RO (`specs/`, `tasks/`, `tracking/`, `docs/`) | N/A | Piloté par `gravity-architect` |

## Flux inter-composants (`DEC-ARCH-01` & `SPI-1..4`)

```mermaid
flowchart LR
  SSOT["gravity/shared/gravity_shared/"] -->|sync_shared.py SHA-256| VEND["*/plugin/_shared/"]
  WS[gravity-workshop] -->|wave_plan_v1| ARCH[gravity-architect]
  ARCH -->|export_wave| WF[gravity-workflow]
  WF -->|git worktree + swarm| REPOS["Dépôts ../gravity* (main)"]
  REPOS -->|install / update| HOME["$GRAVITY_HOME/<mod>/"]
  BRAIN["~/.gemini/antigravity/brain/"] -->|transcript.jsonl| MET[gravity-metrics]
  MET -->|signal_v1 SPI-3| HOME
  WF -->|signal_bus RO| HOME
  CORE[gravity Core] -->|MCP App + SPI-1| HOME
```

## Frontières architecturales
- **SSOT partagé (`SPI-4`) :** `gravity/shared/gravity_shared/` (`atomic_io`, `file_lock`, `path_safety`, `hook_runtime`, `installer_core`, `validator_core`, `transcript_reader`, `signal_bus`) est projeté en lecture seule vers `*/plugin/_shared/` + `*/plugin/.shared_manifest.json` (SHA-256, actif sur les 4 dépôts plugins). Zéro édition manuelle dans `plugin/_shared/`.
- **Atelier vs Produits :** aucune spec transverse ni feuille de route écosystème dans les 4 dépôts produits ; toute conception vit dans `gravity-workshop` (`public_mode: false`).
- **Zéro fichier workspace cible :** les 4 plugins stockent leur état sous `$GRAVITY_HOME/<subdir>/` (`core`, `architect`, `workflow`, `metrics`, `signals`).
- **Zéro dépendance externe :** `plugin/`, `shared/`, `install.py` et `tests/` sont strictement en bibliothèque standard Python 3.10+ (Linux et Windows).
- **Lecture DDD / Hexagonale ([hexagonal-and-ddd.md](hexagonal-and-ddd.md)) :** 4 *Bounded Contexts* produits + atelier privé, *Shared Kernel* `gravity_shared`, ports `SPI-1..4` (`module.json`, `dashboard_provider.py`, `capture_policy`, `signal_v1`), adapteurs CLI / MCP / hooks et stockage `$GRAVITY_HOME`.
