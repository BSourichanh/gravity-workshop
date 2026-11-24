# Suivi Projet — Gravity Workflow (`gravity-workflow`)

<!-- AUTO:START:project-meta:gravity-workflow -->
- **Dépôt :** `../gravity-workflow`
- **Rôle :** Harnais multi-agents, workflows orchestrateurs, garde-fous fail-closed, evals et /caveman
- **Release (`main`) :** `v0.4.0` (`658d8b9`) — [`gravity-workflow-CHANGELOG.md`](../../archives/changelogs/gravity-workflow-CHANGELOG.md)
- **Branche `dev` :** `793d510` (`+5` vs `main`, +5 post-`v0.4.0`), manifeste `0.4.0`
- **Installé local :** `0.4.0` *(aligné)*
- **WIP en cours :** Propre (`0` fichier)
- **Dernière synchro :** `2026-11-24`
<!-- AUTO:END:project-meta:gravity-workflow -->

---

## 1. Architecture actuelle
- **Orchestrateur (`plugin/`) :** 9 champs, `module.json` v1 (`workflow`, `ui.mode: "none"` -> `/gravity dashboard`), 3 profils (`evo`, `--no-verify`), `/grill-me`, `/caveman`, `evals/cases.json` (`[manual]` studio), clôture `metrics` racine.
- **Pipelines (`workflows/review_pipeline.py`, `patch_apply.py`) :** natif `await` (`run_workflow`), mode `caveman ultra` autonome (`0 ask_question`), auto-apply `last_verified.patch` sur `dev`, `$GRAVITY_WORKFLOW_HOME/workspaces/<hash>/`.
- **Garde-fous & install (`hooks/policy/`, `validators/`, `install.py`) :** `PreToolUse` (7 modules, exemption `2>/dev/null`), `plugin_validator.py` + `patch_apply` & regex split, `install.py` Core-safe (`--strict`).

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
  - [`2026-11-24-gravity-workflow-docs-templates-integrity.md`](../../tasks/archive/2026-11-24-gravity-workflow-docs-templates-integrity.md) (`ready`)
  - [`2026-11-24-w1-workflow-autonomy-fix.md`](../../tasks/archive/2026-11-24-w1-workflow-autonomy-fix.md) (`done`)
  - [`2026-11-24-w2-workflow-studio-evals.md`](../../tasks/archive/2026-11-24-w2-workflow-studio-evals.md) (`done`)
  - *(+9 plus anciennes dans `tasks/archive/`)*
<!-- AUTO:END:project-tasks:gravity-workflow -->

### Pistes actives
- `dev` (`793d510`) livre contrat autonome Bridge, split `patch_apply.py` + `await` natif & evals studio ; backlog : découper `python_ast.py` (`1 976 L`), nettoyer worktrees résiduels & release `main` sur accord humain.
