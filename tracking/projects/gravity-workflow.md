# Suivi Projet — Gravity Workflow (`gravity-workflow`)

<!-- AUTO:START:project-meta:gravity-workflow -->
- **Dépôt :** `../gravity-workflow`
- **Rôle :** Harnais multi-agents, workflows orchestrateurs, garde-fous fail-closed, evals et /caveman
- **Release (`main`) :** `v0.4.0` (`658d8b9`) — [`gravity-workflow-CHANGELOG.md`](../../archives/changelogs/gravity-workflow-CHANGELOG.md)
- **Branche `dev` :** `cab1056` (`+13` vs `main`, +13 post-`v0.4.0`), manifeste `0.4.0`
- **Installé local :** `0.4.0` *(aligné)*
- **WIP en cours :** Propre (`0` fichier)
- **Dernière synchro :** `2026-11-26`
<!-- AUTO:END:project-meta:gravity-workflow -->

---

## 1. Architecture actuelle
- **Orchestrateur (`plugin/`) :** 9 champs, `module.json` v1 (`workflow`, `ui.mode: "none"`), 3 profils (`evo`, `--no-verify`), `/grill-me`, `/caveman`, `evals/cases.json` (`[manual]`), `metrics_signals.py` (`0` Bridge).
- **Pipelines (`wave_runner.py`, `review_pipeline.py`, `patch_apply.py`) :** `run_workflow` `parallel` *fail-isolated* en worktrees (`$GRAVITY_HOME/workflow/worktrees/`), skip `Planner` sur `plan_file`, watchdogs `900s`/`360s`, auto-apply `dev` + `try/finally` cleanup.
- **Garde-fous & install (`hooks/policy/`, `validators/`, `install.py`, `tests/`) :** `PreToolUse` (7 modules), `plugin_validator.py`, `tests/` `< 60s` (`test_fresh_install_and_strict_validation`, `test_rollback_on_validation_failure`).

## 2. Dernière release (`v0.4.0` — `2026-11-24`)
- **`v0.4.0` (`658d8b9`) :** `test_unit.py` (`9` suites), `hooks/policy/` (`7` modules), retrait sidecar `4789`, `install --strict` (`11/11`), `44/44` unit ([CHANGELOG](../../archives/changelogs/gravity-workflow-CHANGELOG.md)).
- **`0.3.0` (`c2f5fbc`) :** 3 profils, `$GRAVITY_HOME/workflow`, `evo`, `metrics_signals.py`.

## 3. Invariants (source unique)
- **`dev`** ; Git chef d'orchestre ; **KISS/YAGNI/DRY/SOLID/CUPID** ; **100 % stdlib Python 3** ; 9 champs sans BOM + `module.json` v1 ; préserver Core `gravity` ; `"python3"` (`hooks.json`) ; `docs/` synchro.
- Vérifs : `plugin/scripts/validate.py --strict`, `validate.py --workspace workspace-template --strict`, `plugin/scripts/test_unit.py`, `unittest discover -s tests`.

## 4. Tasks & Pistes actives
<!-- AUTO:START:project-tasks:gravity-workflow -->
- **Tasks en attente (`tasks/`) :**
  - [`2026-11-25-w1-gravity-workflow-live-progress.md`](../../tasks/2026-11-25-w1-gravity-workflow-live-progress.md) (`ready`) — *Task — `gravity-workflow` : Vraie progression `live_state.json` (atelier, vagues et tâches)*
- **Tasks archivées (`tasks/archive/`) :**
  - [`2026-11-25-w1-workflow-fix-untracked-patch.md`](../../tasks/archive/2026-11-25-w1-workflow-fix-untracked-patch.md) (`done`)
  - [`2026-11-25-w1-workflow-install-source-link.md`](../../tasks/archive/2026-11-25-w1-workflow-install-source-link.md) (`done`)
  - [`2026-11-25-w2-workflow-swarm-wave-cli.md`](../../tasks/archive/2026-11-25-w2-workflow-swarm-wave-cli.md) (`done`)
  - *(+16 plus anciennes dans `tasks/archive/`)*
<!-- AUTO:END:project-tasks:gravity-workflow -->

### Pistes actives
- `dev` (`cab1056`, `+13`) : Swarm défaut (`swarm_wave.py`), `git add -N` filtré & garde worktree `apply_verified_patch` (`ACT-05-02`, `97/97` tests) ; backlog : Lot C (`ACT-05-05/07/08`), SRP `python_ast.py`/`patch_apply.py`, release `main`.
