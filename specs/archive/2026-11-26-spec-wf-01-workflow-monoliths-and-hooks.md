# Refonte `gravity-workflow` (décomposition monolithes, `_shared`, `SPI-1`/`SPI-3`, Snap & cleanup)

- **Spec ID :** `SPEC-WF-01`
- **Date :** 2026-11-26
- **Statut :** `validated`
- **Critères d'acceptation :** `AC-4`, `AC-5`
- **Projets impactés :** `gravity-workflow`
- **Tasks :** [`2026-11-26-w6-workflow-split-python-ast.md`](../tasks/archive/2026-11-26-w6-workflow-split-python-ast.md), [`2026-11-26-w7-workflow-split-inline-scripts.md`](../tasks/archive/2026-11-26-w7-workflow-split-inline-scripts.md), [`2026-11-26-w8-workflow-profile-evo-and-signals.md`](../tasks/archive/2026-11-26-w8-workflow-profile-evo-and-signals.md), [`2026-11-26-w9-workflow-worktrees-swarm-and-runner.md`](../tasks/archive/2026-11-26-w9-workflow-worktrees-swarm-and-runner.md), [`2026-11-26-w10-workflow-install-and-validators.md`](../tasks/archive/2026-11-26-w10-workflow-install-and-validators.md), [`2026-11-26-w11-workflow-hooks-shared-runtime.md`](../tasks/archive/2026-11-26-w11-workflow-hooks-shared-runtime.md), [`2026-11-26-w12-workflow-spi-evals-and-cleanup.md`](../tasks/archive/2026-11-26-w12-workflow-spi-evals-and-cleanup.md)

---

## 1. Problème & Critères de succès
- **Problème (`#17–#23`, `#29`, `EC-1`, `EC-2`, `EC-6`):** `gravity-workflow` cumule deux monolithes `FAIL` (`python_ast.py` `1 976` L `[dev]` / `1 297` L `[main]`, `install.py` `1 877` L `[dev]` / `1 762` L `[main]`) et trois `WARN` (`inline_scripts.py` `1 379` L, `profile_engine.py` `1 278` L, `patch_apply.py` `954` L `[dev]`), lit directement `history.jsonl` dans `metrics_signals.py`, affiche `"0/8"` dans `state_writer.py:229`, duplique `hook_runtime.py` et `validators/base.py`, et manque le fournisseur `SPI-1`.
- **Exigences & contrats couverts :** `R3`, `R4`, `AC-4`, `AC-5`, `#17–#23`, `#29`, `EC-1`, `EC-2`, `EC-6`, `C1–C3`, `C8`, `C9`, `C11`, `C12`, `SPI-1`, `SPI-3`, `SPI-4`.
- **Résultat mesurable :**
  1. **Zero monolithe (`< 650` L/module) :** `python_ast.py` scindé en `4` modules (`python_ast_eval.py`, `python_ast_imports.py`, `python_ast_readonly.py`, `python_ast.py`) ; `inline_scripts.py` en `3` modules (`js_eval.py`, `stdin_inspect.py`, `inline_scripts.py`) ; `profile_engine.py` en `profile_engine.py` + `evo_engine.py` ; `patch_apply.py` en `worktree_ops.py` + `patch_apply.py` ; `install.py` (`~75` L) et `validate.py`/`validators/*` (`< 350` L) sur `_shared`.
  2. **Contrats & sécurité :** `PreToolUse` fail-closed sur 17 outils (`EC-2`), `evo` strictement consultatif, `metrics_signals.py` migré sur `_shared.signal_bus` (`SPI-3`), `state_writer.py` `"0/8"` -> `"0/0"`, repli Snap `~/gravity-worktrees` (`EC-6`) unifié dans `worktree_ops.py` + `swarm_wave.py`, tous les hooks sur `_shared.hook_runtime`, suppression `hooks/hook_runtime.py` ; `harness-session-caveman` (`SessionStart`) désactivé via `"enabled": false` dans `plugin/hooks.json` (directive `2026-11-26T12:08:26Z`), script `session_start_caveman.py` et skill `/caveman` préservés ; `PreToolUse`/`PostToolUse`/`Stop` actifs.
  3. **Fournisseur `SPI-1` & propreté :** `scripts/dashboard_provider.py` (`< 450` L) + `config/module.json` (`SPI-1`/`SPI-3`), garde-fou `_is_workflow_runtime()` conservé dans `evals/run_suite.py`, `evals/cases.json` et docs nettoyés de `gravity-studio`/`gravity-bridge` (100 % EN, `SKILL.md <= 160` c).

## 2. Capacités existantes vérifiées
- Code `[main]` (`658d8b9`) : `hooks/policy/{python_ast,inline_scripts,evaluator}.py`, `hooks/{pre_tool_guard,post_tool_format,session_start_caveman,stop_session_logger,safety_policy}.py`, `observability/{profile_engine,metrics_signals,state_writer}.py`, `workflows/review_pipeline.py`, `install.py`, `scripts/validate.py`, `scripts/validators/*`, `evals/run_suite.py`.
- Sources `[dev]` (`cab1056`) : `workflows/{patch_apply,swarm_wave,wave_runner}.py`, tests `test_{swarm_wave,wave_runner}.py`.
- Conception M1 : [`01-cahier-des-charges.md`](../docs/conception/01-cahier-des-charges.md) (`#17–#23`, § 5.1–5.2), [`02-userflows.md`](../docs/conception/02-userflows.md) (`F4`, `F6`).

## 3. Options & Arbitrage
| Option | Avantages | Risques / Coût | Verdict |
|---|---|---|---|
| **A — Décomposition incrémentale en 7 lots séquentiels (`W6..W12`, `<= 5` fichiers code/lot)** | Zéro collision `target_project`/vague, préserve les exports publics et 100 % des tests | Exige suivi ordonné `WF-01a -> 01b -> 02 -> 03 -> 04a -> 04b -> 04c` | **Retenue** |
| B — Refonte en un lot massif | Dépasse `<= 5` fichiers et bloque `waves.py` | Viole `Porte 2` | Rejetée |

## 4. Architecture retenue
- `TASK-WF-01a` (`W6`) : split `python_ast.py` (4 fichiers).
- `TASK-WF-01b` (`W7`) : split `inline_scripts.py` (3 fichiers).
- `TASK-WF-02` (`W8`) : `profile_engine.py` + `evo_engine.py`, `metrics_signals.py` (`SPI-3`), `state_writer.py` (`"0/0"` + `_shared`), `stop_session_logger.py` (`_shared.hook_runtime`).
- `TASK-WF-03` (`W9`) : `worktree_ops.py` + portage/split `patch_apply.py`, `swarm_wave.py`, `wave_runner.py`, `review_pipeline.py`.
- `TASK-WF-04a` (`W10`) : `install.py` (`~75` L), `validate.py`, `validators/{base,plugin_validator,workspace_validator}.py` sur `_shared`.
- `TASK-WF-04b` (`W11`) : `hooks/{pre_tool_guard,post_tool_format,session_start_caveman,safety_policy}.py` + `policy/evaluator.py` sur `_shared.hook_runtime` (et `harness-session-caveman` `"enabled": false` dans `plugin/hooks.json`).
- `TASK-WF-04c` (`W12`) : `scripts/dashboard_provider.py` (`SPI-1`), `config/module.json`, `evals/{cases.json,run_suite.py}`, suppression `hooks/hook_runtime.py`.

## 5. Impacts & Invariants vérifiés
- Contrôle effectué contre [`tracking/projects/gravity-workflow.md`](../tracking/projects/gravity-workflow.md) et [`docs/conception/00-INDEX.md`](../docs/conception/00-INDEX.md).
- `--no-verify` / `unsafe` jamais persistés dans `profile.json` ; `evo` jamais auto-mutatif ; `PreToolUse` fail-closed ; `SessionStart` `harness-session-caveman` désactivé (`"enabled": false`) en `hooks.json`.

## 6. Découpage en tasks (vagues)

| Task ID | Vague | Dépôt cible | Fichier task | Résumé |
|---|---|---|---|---|
| `TASK-WF-01a` | `6` *(done)* | `gravity-workflow` | [`2026-11-26-w6-workflow-split-python-ast.md`](../tasks/archive/2026-11-26-w6-workflow-split-python-ast.md) | Scinder `policy/python_ast.py` en 4 modules `< 650` L + tests |
| `TASK-WF-01b` | `7` *(done)* | `gravity-workflow` | [`2026-11-26-w7-workflow-split-inline-scripts.md`](../tasks/archive/2026-11-26-w7-workflow-split-inline-scripts.md) | Scinder `policy/inline_scripts.py` en 3 modules `< 600` L + tests |
| `TASK-WF-02` | `8` *(done)* | `gravity-workflow` | [`2026-11-26-w8-workflow-profile-evo-and-signals.md`](../tasks/archive/2026-11-26-w8-workflow-profile-evo-and-signals.md) | `profile_engine.py` + `evo_engine.py`, `metrics_signals.py` (`SPI-3`), `state_writer.py` (`"0/0"`), `stop_session_logger.py` |
| `TASK-WF-03` | `9` *(done)* | `gravity-workflow` | [`2026-11-26-w9-workflow-worktrees-swarm-and-runner.md`](../tasks/archive/2026-11-26-w9-workflow-worktrees-swarm-and-runner.md) | `worktree_ops.py`, `patch_apply.py`, `swarm_wave.py`, `wave_runner.py`, `review_pipeline.py` (Snap `EC-6`) |
| `TASK-WF-04a` | `10` *(done)* | `gravity-workflow` | [`2026-11-26-w10-workflow-install-and-validators.md`](../tasks/archive/2026-11-26-w10-workflow-install-and-validators.md) | Slimmer `install.py` (`~75` L) & `validate.py`/`validators/*` sur `_shared` |
| `TASK-WF-04b` | `11` *(done)* | `gravity-workflow` | [`2026-11-26-w11-workflow-hooks-shared-runtime.md`](../tasks/archive/2026-11-26-w11-workflow-hooks-shared-runtime.md) | Migrer `pre_tool_guard`, `post_tool_format`, `session_start_caveman`, `safety_policy`, `evaluator` sur `_shared.hook_runtime` (`SessionStart` `"enabled": false` dans `hooks.json`) |
| `TASK-WF-04c` | `12` *(done)* | `gravity-workflow` | [`2026-11-26-w12-workflow-spi-evals-and-cleanup.md`](../tasks/archive/2026-11-26-w12-workflow-spi-evals-and-cleanup.md) | `dashboard_provider.py` (`SPI-1`), `module.json`, `evals/*` (clean `gravity-studio`), retrait `hooks/hook_runtime.py` |
