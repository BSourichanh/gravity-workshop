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
- **Orchestrateur (`plugin/`) :** 9 champs, `module.json` v1 (`workflow`, `ui.mode: "none"`), 3 profils (`evo`, `--no-verify`), `/grill-me`, `/caveman`, `evals/cases.json` (`[manual]` studio), `metrics_signals.py` (`0` Bridge actif).
- **Pipelines (`workflows/wave_runner.py`, `review_pipeline.py`, `patch_apply.py`) :** exécution native `run_workflow` `parallel` *fail-isolated* en `git worktree` détachés (`$GRAVITY_HOME/workflow/worktrees/`), saut `Planner` sur `plan_file` (`0` token), watchdogs `900s`/`360s`, auto-apply `dev` + `try/finally` cleanup, directives PowerShell/anti-polling/`EndLine`.
- **Garde-fous & install (`hooks/policy/`, `validators/`, `install.py`, `tests/`) :** `PreToolUse` (7 modules), `plugin_validator.py`, suite `tests/` accélérée (`< 60s` solo, `test_fresh_install_and_strict_validation` & `test_rollback_on_validation_failure` non mockés).

## 2. Dernière release (`v0.4.0` — `2026-11-24`)
- **`v0.4.0` (`658d8b9`) :** `test_unit.py` (`9` suites) & `safety_policy.py` -> `hooks/policy/` (`7` modules), retrait sidecar `4789` (`ui.mode: "none"`), UX, `install --strict` (`11/11`), `44/44` unit ([CHANGELOG](../../archives/changelogs/gravity-workflow-CHANGELOG.md)).
- **`0.3.0` (`c2f5fbc`) :** 3 profils, `$GRAVITY_HOME/workflow`, `evo`, `metrics_signals.py`.

## 3. Invariants (source unique)
- Branche **`dev`** ; Git/versioning chef d'orchestre uniquement ; **KISS, YAGNI, DRY, SOLID, CUPID** ; **100 % stdlib Python 3**.
- Manifeste strict 9 champs sans BOM + contrat `config/module.json` v1 ; préservation du plugin Core `gravity` par `install.py`/`uninstall.py` ; `"python3"` (`hooks.json`) ; `docs/` synchro.
- Vérifs : `plugin/scripts/validate.py --strict`, `validate.py --workspace workspace-template --strict`, `plugin/scripts/test_unit.py`, `unittest discover -s tests`.

## 4. Tasks & Pistes actives
<!-- AUTO:START:project-tasks:gravity-workflow -->
- **Tasks en attente (`tasks/`) :** aucune.
- **Tasks archivées (`tasks/archive/`) :**
  - [`2026-11-25-w1-workflow-fix-untracked-patch.md`](../../tasks/archive/2026-11-25-w1-workflow-fix-untracked-patch.md) (`done`)
  - [`2026-11-25-w1-workflow-install-source-link.md`](../../tasks/archive/2026-11-25-w1-workflow-install-source-link.md) (`done`)
  - [`2026-11-25-w2-workflow-swarm-wave-cli.md`](../../tasks/archive/2026-11-25-w2-workflow-swarm-wave-cli.md) (`done`)
  - *(+14 plus anciennes dans `tasks/archive/`)*
<!-- AUTO:END:project-tasks:gravity-workflow -->

### Pistes actives
- `dev` (`cab1056`, `+13`) livre bascule Swarm défaut (`swarm_wave.py`), intention `git add -N` filtrée & garde worktree `apply_verified_patch` (`ACT-05-02`, `97/97` tests verts) ; backlog : Lot C (`ACT-05-05/07/08`), SRP `python_ast.py`/`patch_apply.py` & release `main`.
