---
id: known-tech-debt
layer: warm
domain: architecture
scope: [gravity-workshop, gravity, gravity-architect, gravity-workflow, gravity-metrics]
ssot: true
depends_on: [module-registry-and-ui]
files:
  - AGENTS.md
  - docs/conception/01-cahier-des-charges.md
  - ../gravity/plugin/dashboard/providers/__init__.py
  - ../gravity-metrics/plugin/metrics/collector.py
  - ../gravity-metrics/plugin/hooks/pre_invocation_metrics.py
  - ../gravity-workflow/plugin/hooks/policy/python_ast.py
  - ../gravity-workflow/plugin/observability/profile_engine.py
---

# Dettes Techniques & Plan de Résorption (M3–M5)

Faiblesses identifiées sur `main` et `archive/pre-refonte-dev` et résorbées par les chantiers M3–M5 (`DEC-ARCH-01`).
**Hors-périmètre :** backlog archivé (`specs/archive/2026-11-23-backlog-idees-v0.3.md`).

## 1. Couplages inversés -> Contrats `SPI-1..SPI-3`
- **Providers codés en dur dans Core (`SPI-1`) :** sur `main`/`dev`, `gravity` embarque `architect_provider.py`, `metrics_provider.py`, `workflow_provider.py`, `live_tree.py`. **Livré M4 (`gravity`/`architect`) :** `spi.py` actif, providers legacy supprimés, `dashboard_provider.py` `architect` (M5 pour `workflow`/`metrics`).
- **Bus `signals` fictif (`SPI-3`) :** `gravity-workflow/plugin/observability/metrics_signals.py` lit `history.jsonl` directement. **Cible M3/M5 (`TASK-SHARED-05`, `TASK-WF-02`, `TASK-MET-01b`) :** enveloppe `signal_v1` via `_shared.signal_bus`.
- **Fuite hook `PreInvocation` (`SPI-2`) :** `pre_invocation_metrics.py` code en dur des regexes de routage vers `/gravity-architect`. **Cible M5 (`TASK-MET-02`) :** lecture dynamique de `capture_policy` dans `core/modules.json`.

## 2. Duplications -> `gravity_shared` (`SPI-4`, M3)
- **Installeurs & validateurs (~8 683 LOC) :** `4 × install.py` + `4 × validate.py` unifiés dans `gravity/shared/gravity_shared/{installer_core,validator_core}.py` (`TASK-SHARED-03/04`), projetés dans `*/plugin/_shared/` avec vérification SHA-256 (`sync_shared.py --check`).
- **Primitives & transcripts :** `atomic_io`, `file_lock` (correction silent-proceed Windows dans `history.py`/`lifecycle.py`), `path_safety` (parité `is_junction` NTFS), `hook_runtime`, `transcript_reader` (`TASK-SHARED-01/02`).

## 3. Monolithes critiques à décomposer (`< 800` L/module)

| Fichier (`main` / `archive/pre-refonte-dev`) | Taille max | Cible SRP (M4–M5) |
|---|---|---|
| `../gravity-metrics/plugin/metrics/collector.py` | `3 588 L` | `5` modules `< 750 L` (`TASK-MET-01a`) |
| `../gravity-workflow/plugin/hooks/policy/python_ast.py` | `1 976 L` | `4` modules `< 650 L` (`TASK-WF-01a`) |
| `../gravity-workflow/install.py` | `1 877 L` | Lanceur `~75 L` + `_shared.installer_core` |
| `../gravity/plugin/scripts/init_env.py` | `1 420 L` | `init_env.py` + `core/doctor.py` + `core/overview.py` *(livré M4)* |
| `../gravity-workflow/plugin/hooks/policy/inline_scripts.py` | `1 379 L` | `3` modules `< 600 L` (`TASK-WF-01b`) |
| `../gravity-workflow/plugin/observability/profile_engine.py` | `1 278 L` | `profile_engine.py` + `evo_engine.py` (`TASK-WF-02`) |

## 4. Fragilités, bugs et reliquats à corriger
- **Bugs ciblés :** écriture non atomique `history.py`, faux défaut `"0/8"` -> `"0/0"` (`live_progress.py`, fait M4), repli Snap `/snap/bin/agy` (`~/gravity-worktrees` et temp non caché en `finally`), suppression des reliquats legacy (anciens noms d'atelier/bridge et ancien serveur MCP `gravity-metrics` présent sur `main`).
- **Isolation règles/hooks :** garder l'atelier `gravity-workshop` ouvert en mono-workspace (`Porte 3`) pour éviter la collision multi-root des `8` `AGENTS.md` dans `defaultRulesBudget` (`20k` tokens).
