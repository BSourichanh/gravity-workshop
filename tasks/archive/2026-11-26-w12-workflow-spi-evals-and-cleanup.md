# Task — `gravity-workflow` : `dashboard_provider.py` (`SPI-1`), `module.json`, `evals/*` & retrait `hook_runtime.py`

- **Task ID :** `TASK-WF-04c`
- **Spec ID :** `SPEC-WF-01`
- **Spec source :** `specs/2026-11-26-spec-wf-01-workflow-monoliths-and-hooks.md`
- **Acceptance Criteria Covered :** `AC-4`, `AC-5`
- **Date / Statut :** `2026-11-26` — `done` *(commits `refonte/socle` : `1563d33`, `7fc618a`)*
- **Vague :** `12`
- **Nom de vague :** `M5 Workflow — SPI Provider, Evals & Cleanup`
- **Dépôt cible :** `gravity-workflow` (../gravity-workflow)
- **Branche attendue :** `refonte/socle`
- **Dépendances :** `2026-11-26-w11-workflow-hooks-shared-runtime`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Créer `plugin/scripts/dashboard_provider.py` (`SPI-1`, `< 450` L) exposant l'état live Workflow (`live_state.json`, `runs.jsonl`, `profile.json`, `signal_v1`), déclarer `dashboard` (`SPI-1`) et `signals.consumes` (`SPI-3`) dans `plugin/config/module.json`, nettoyer les références `gravity-studio`/`gravity-bridge` dans `plugin/evals/cases.json` et la documentation (`100 %` EN, `SKILL.md <= 160` car.), maintenir `_is_workflow_runtime()` dans `plugin/evals/run_suite.py`, et supprimer l'ancien `plugin/hooks/hook_runtime.py`.

## Décisions figées
- Décision 1 : Conserver intact le garde-fou `_is_workflow_runtime()` (`run_suite.py ~L29-L36`) pour la frontière `run_workflow` Antigravity.
- Décision 2 : Supprimer intégralement `gravity-studio` et `gravity-bridge` de `evals/cases.json`, `docs/` et `references/` (`100 %` EN, `SKILL.md <= 160` car.).

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/scripts/dashboard_provider.py` *(code, 1/5)*
  - `plugin/config/module.json` *(code/config JSON, 2/5)*
  - `plugin/evals/cases.json` *(code/config JSON, 3/5)*
  - `plugin/evals/run_suite.py` *(code, 4/5)*
  - `plugin/hooks/hook_runtime.py` *(code supprimé, 5/5)*
  - `plugin/skills/gravity-workflow/SKILL.md`, `plugin/skills/gravity-workflow/references/*.md`, `README.md`, `plugin/README.md`, `tests/test_sidecar_widget.py` *(docs & tests, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` en worktree)*
- **Exclu :** fichiers de `gravity`, `gravity-metrics`, `gravity-architect`.

## Ancres exactes
- `plugin/scripts/dashboard_provider.py::get_workflow_view (~L1-L420)` — *new file : fournisseur `SPI-1` CLI (`--view workflow --since-signature --json`, `< 450` L)*
- `plugin/config/module.json::schema_version (~L1-L40)` — *déclarer `dashboard` (`SPI-1`) et `signals.consumes` (`["session-metrics"]` `SPI-3`)*
- `plugin/evals/cases.json (~L1-L179)` — *nettoyer références `gravity-studio`/`gravity-bridge` dans le tableau JSON racine et aligner sur `[dev]`*
- `plugin/evals/run_suite.py::_is_workflow_runtime (~L29-L324)` — *vérifier maintien garde-fou `_is_workflow_runtime()` et `0` ref legacy*
- `plugin/hooks/hook_runtime.py::read_stdin_text (~L1-L143)` — *suppression du module dupliqué (remplacé par `_shared.hook_runtime`)*

## Invariants à respecter
- Branche `refonte/socle`, 100 % stdlib Python 3.10+, `< 450` L, `validate.py --strict` vert, `SKILL.md <= 160` car., docs EN.

## Critères d'acceptation & Vérifications obligatoires
- [x] `dashboard_provider.py --view workflow --json` conforme `SPI-1` ; `hooks/hook_runtime.py` supprimé ; `0` hit `gravity-studio`/`gravity-bridge` dans `gravity-workflow`.
- [x] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [x] Commandes passées avec 0 erreur :
  ```bash
  python3 -m unittest discover -s tests -p "test_*.py"
  python3 plugin/scripts/validate.py --strict
  ```

## Retour attendu pour l'atelier
Fournir taille `dashboard_provider.py`, résultat `unittest` 100 % + `validate --strict` et confirmation `CHANGELOG.md`.
