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

# Dettes Techniques & Bilan de Résorption (`M1–M6 DONE`)

Faiblesses identifiées avant refonte et résorbées sur `main` (`DEC-ARCH-01`, `VICTORY CONFIRMED`).
**Hors-périmètre :** backlog archivé (`specs/archive/2026-11-23-backlog-idees-v0.3.md`).

## 1. Couplages inversés -> Résorbés (`SPI-1..SPI-3`)
- **Providers codés en dur dans Core (`SPI-1`) :** `architect_provider.py`, `metrics_provider.py`, `workflow_provider.py`, `bridge_provider.py` supprimés ; `spi.py` délègue aux `*/scripts/dashboard_provider.py` des 3 compagnons (`shell=False`, vues métier + `health`/`live-meta`).
- **Bus `signals` (`SPI-3`) :** `_shared.signal_bus` actif (`$GRAVITY_HOME/signals/session-metrics/<slug>.json`, enveloppe `signal_v1`, `SPI-3` pur sans repli `history.jsonl`).
- **Hook `PreInvocation` (`SPI-2`) :** `pre_invocation_metrics.py` lit dynamiquement `capture_policy` dans `core/modules.json` (zéro regex `/gravity-architect`).

## 2. Duplications -> Unifiées (`gravity_shared` `SPI-4`)
- **Installeurs & validateurs (~8 683 LOC) :** `4 × install.py` (~70–99 L) + `4 × validate.py` (< 350 L) délégués à `gravity/shared/gravity_shared/{installer_core,validator_core}.py`, projetés dans `*/plugin/_shared/` (SHA-256 via `sync_shared.py --check`).
- **Primitives & transcripts :** `atomic_io`, `file_lock` (fail-closed `TimeoutError`), `path_safety` (parité `is_junction` NTFS), `hook_runtime`, `transcript_reader` unifiés (`0` stub `hook_runtime.py` dupliqué).

## 3. Monolithes résorbés (`0` fichier `plugin/` `> 800` L, max `731` L)

| Fichier pré-refonte (`archive/pre-refonte-dev`) | Avant | Livré sur `main` (`<= 800` L) |
|---|---|---|
| `../gravity-metrics/plugin/metrics/collector.py` | `3 588 L` | `5` modules (`collector`, `prompt_classifier`, `transcript_index`, `agent_tree`, `milestone_analyzer`, max `711 L`) |
| `../gravity-workflow/plugin/hooks/policy/python_ast.py` | `1 976 L` | `8` modules (`python_ast{,_eval,_imports,_readonly,_state,_flow,_cands,_calls}.py`, `< 650 L`) |
| `../gravity-workflow/install.py` *(racine)* | `1 877 L` | Lanceur mince (`~75 L`) + `_shared.installer_core` |
| `../gravity/plugin/scripts/init_env.py` | `1 420 L` | `init_env.py` + `core/doctor.py` + `core/overview.py` |
| `../gravity-workflow/plugin/hooks/policy/inline_scripts.py` | `1 379 L` | `3` modules (`inline_scripts`, `js_eval`, `stdin_inspect`, `< 600 L`) |
| `../gravity-workflow/plugin/observability/profile_engine.py` | `1 278 L` | `profile_engine.py` + `evo_engine.py` |

## 4. Points d'attention résiduels (hors périmètre M1–M6)
- **Corrigés en M4–M6 & post-M6 :** écriture atomique + verrou fail-closed `history.py`, `"0/0"` `live_progress`, repli Snap `/snap/bin/agy`, `SessionStart` `"enabled": false`, compatibilité Python 3.10 strict (`0` PEP 701), retrait refs `gravity-studio`/`gravity-bridge`, découplage `SPI-1` `health` (`doctor`/`overview`) et `live-meta` (`live_provider`).
- **Ouverts pour la suite :** ajout CI GitHub Actions (runners Linux + Windows) et outillage linter JS/tests DOM pour `plugin/mcp/ui/*_js.py`.
- **Isolation règles/hooks :** garder `gravity-workshop` ouvert en mono-workspace (`Porte 3`) pour `defaultRulesBudget` (`20k`).
