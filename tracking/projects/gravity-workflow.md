# Suivi Projet — Gravity Workflow (`gravity-workflow`)

<!-- AUTO:START:project-meta:gravity-workflow -->
- **Dépôt :** `../gravity-workflow`
- **Rôle :** Harnais multi-agents, workflows orchestrateurs, garde-fous fail-closed, evals et /caveman
- **Release (`main`) :** `v0.4.0` (`658d8b9`) — [`CHANGELOG.md`](../../../gravity-workflow/CHANGELOG.md)
- **Branche `dev` :** `cab1056` (`+13` vs `main`, +13 post-`v0.4.0`), manifeste `0.4.0`
- **Installé local :** `0.4.0` *(aligné)*
- **WIP en cours :** Propre (`0` fichier)
- **Dernière synchro :** `2026-11-26`
<!-- AUTO:END:project-meta:gravity-workflow -->

---

## 1. Architecture actuelle
- **Orchestrateur (`plugin/`) :** 9 champs, `module.json` v1 (`workflow`, `ui.mode: "none"`), hooks `PreToolUse`/`PostToolUse`/`Stop` actifs + `SessionStart` `harness-session-caveman` (`"enabled": false` ; `/caveman` & script préservés), 3 profils (`evo`, `--no-verify`), `evals`.
- **Pipelines (`wave_runner.py`, `review_pipeline.py`, `patch_apply.py`) :** `run_workflow` `parallel` *fail-isolated* en worktrees (`$GRAVITY_HOME/workflow/worktrees/`), skip `Planner` sur `plan_file`, watchdogs `900s`/`360s`, auto-apply `dev` + `try/finally` cleanup.
- **Garde-fous & install (`hooks/policy/`, `validators/`, `install.py`, `tests/`) :** `PreToolUse` (7 modules), `plugin_validator.py`, `tests/` `< 60s` (`test_fresh_install_and_strict_validation`, `test_rollback_on_validation_failure`).

## 2. Dernière release (`v0.4.0` — `2026-11-24`)
- **`v0.4.0` (`658d8b9`) :** `test_unit.py` (`9` suites), `hooks/policy/` (`7` modules), retrait sidecar `4789`, `install --strict` (`11/11`), `44/44` unit ([CHANGELOG](../../../gravity-workflow/CHANGELOG.md)).
- **`0.3.0` (`c2f5fbc`) :** 3 profils, `$GRAVITY_HOME/workflow`, `evo`, `metrics_signals.py`.

## 3. Invariants (source unique)
- **`refonte/socle`** (base `main`, archive `dev` `cab1056` RO) ; **KISS/YAGNI/DRY/SOLID/CUPID** ; **100 % stdlib Python 3.10+** ; `_shared/` SHA-256 (`DEC-ARCH-01`) + `SPI-1` / `SPI-3` ; `"python3"` (`hooks.json`).
- Vérifs : `plugin/scripts/validate.py --strict`, `validate.py --workspace workspace-template --strict`, `plugin/scripts/test_unit.py`, `unittest discover -s tests`.

## 4. Tasks & Pistes actives
<!-- AUTO:START:project-tasks:gravity-workflow -->
- **Tasks en attente (`tasks/`) :** 7 tasks M5 (`W6–W12`, `SPEC-WF-01`) en cours — voir [`TRACEABILITY.md`](../TRACEABILITY.md).
- **Tasks archivées (`tasks/archive/`) :**
  - [`2026-11-25-w1-gravity-workflow-live-progress.md`](../../tasks/archive/2026-11-25-w1-gravity-workflow-live-progress.md) (`superseded -> TASK-WF-03`)
  - [`2026-11-25-w1-workflow-fix-untracked-patch.md`](../../tasks/archive/2026-11-25-w1-workflow-fix-untracked-patch.md) (`done`)
  - [`2026-11-25-w2-workflow-swarm-wave-cli.md`](../../tasks/archive/2026-11-25-w2-workflow-swarm-wave-cli.md) (`done`)
  - *(+17 plus anciennes dans `tasks/archive/`)*
<!-- AUTO:END:project-tasks:gravity-workflow -->

### Pistes actives
- **M5 EN COURS (`refonte/socle`) :** split `< 800 L` (`python_ast`, `inline_scripts`, `profile_engine`, `patch_apply`), `_shared` + `SPI-1`/`SPI-3`, `SessionStart` `harness-session-caveman` `"enabled": false`.
