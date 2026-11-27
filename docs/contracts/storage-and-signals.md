---
id: storage-and-signals
layer: warm
domain: contracts
scope: [gravity, gravity-architect, gravity-workflow, gravity-metrics]
ssot: true
depends_on: [ecosystem-topology]
files:
  - docs/conception/01-cahier-des-charges.md
  - ../gravity/plugin/core/registry.py
  - ../gravity-metrics/plugin/metrics/pricing.py
  - ../gravity-metrics/plugin/metrics/lifecycle.py
  - ../gravity-metrics/plugin/metrics/history.py
  - ../gravity-workflow/plugin/observability/state_writer.py
  - ../gravity-workflow/plugin/observability/metrics_signals.py
---

# Contrat de Stockage `$GRAVITY_HOME` & Signaux (`C1–C8`, `SPI-3`)

Arborescence centralisée hors workspace cible, primitives partagées `gravity_shared` et contrat `signal_v1`.
**Hors-périmètre :** schéma interne de chaque rapport Markdown (`../gravity-metrics/plugin/metrics/markdown_report.py`).

## Résolution des répertoires (`C1`)

1. Override module dédié : `$GRAVITY_CORE_HOME`, `$GRAVITY_ARCHITECT_HOME`, `$GRAVITY_WORKFLOW_HOME`, `$GRAVITY_METRICS_HOME`.
2. Sinon : `$GRAVITY_HOME/<subdir>/` (`core`, `architect`, `workflow`, `metrics`, `signals`).
3. Défaut : `~/.gemini/gravity/<subdir>/`.
4. Source externe lue RO : `$ANTIGRAVITY_BRAIN_DIR` (défaut `~/.gemini/antigravity/brain`).

## Fichiers partagés inter-modules (`C4–C8`, `SPI-3`)

| Chemin sous `$GRAVITY_HOME` | Producteur | Consommateurs | Rôle / Contrainte |
|---|---|---|---|
| `core/modules.json` | `gravity` (`init_env.py` / `registry.py`) | Dashboard, `metrics_actions`, `SPI-1`, `SPI-2` | Inventaire atomique (`module.json` v1 + `dashboard` `health`/`live-meta` + `capture_policy`) |
| `core/sources.json` | `installer_core` (4 dépôts), `updater.py` | `gravity` (`/gravity update`) | Provenance dépôts Git locaux |
| `architect/ateliers.json` | `gravity-architect` (`init_workspace`, `sync_tracking`) | `gravity-architect` `SPI-1` (`architect`, `health`) | Registre MRU (max 20 ateliers) |
| `signals/session-metrics/<slug>.json` | `gravity-metrics` (`_shared.signal_bus`) | `gravity-workflow` (`metrics_signals.py`) | Enveloppe `signal_v1` (`SPI-3` pur, 0 repli `history.jsonl`) |
| `metrics/data/history.jsonl` | `gravity-metrics` (`cli.py`, `history.py`) | `gravity-metrics` `SPI-1` (`metrics`, `session-detail`, `live-meta`) | Historique JSONL atomique + verrou fail-closed |
| `metrics/session_meta.json` | `gravity-metrics` (`session_start_metrics.py`, hook off) | `gravity-metrics` (`lifecycle.py`, `SPI-1` `live-meta`) | Métadonnées session (hors worktrees) |
| `workflow/live_workspaces.json` | `gravity-workflow` (`state_writer.py`) | `gravity-workflow` `SPI-1` (`workflow`, `health`), `gravity` live | Index des workspaces actifs |
| `workflow/workspaces/<slug>/live_state.json` | `gravity-workflow` (`state_writer.py`) | `gravity-workflow` `SPI-1` (`workflow`), `gravity` live | État temps réel (`progress: "0/0"`, `wave_name`, `tasks[]`) |
| `workflow/workspaces/<slug>/runs.jsonl` | `gravity-workflow` (`stop_session_logger.py`) | `evo_engine.py`, `gravity-metrics` | Journal des fins de tours (`Stop`) |

## Primitives d'intégrité (`gravity_shared`, M3)
- **`_shared.atomic_io` :** temp + `fsync` + `os.replace`, UTF-8 sans BOM, LF, retry borné Windows `WinError 5/32/33`.
- **`_shared.file_lock` :** `fcntl.flock` (POSIX) / `msvcrt.locking` (Windows), **fail-closed (`TimeoutError`)** — corrige le silent-proceed historique de `history_lock`/`state_file_lock`.
- **`_shared.path_safety` :** rejet symlinks et jonctions NTFS (`FILE_ATTRIBUTE_REPARSE_POINT` / `is_junction`), confinement `is_within_root`, validation ZIP en mémoire (`core/bundle.py`).
- **Exclusion bundle ZIP (`C4`, `C5`, `C7`, `C8`) :** `modules.json`, `sources.json`, `live_workspaces.json`, `session_meta.json`, `.lock`, `.db-wal`, `.db-shm` jamais exportés.
