# Task — `gravity-workflow` : Vraie progression `live_state.json` (atelier, vagues et tâches)

- **Vague :** `1`
- **Nom de vague :** `Fondation nommage vagues et progression backend`
- **Dépôt cible :** `gravity-workflow` (`../gravity-workflow`)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`
- **Spec source :** `specs/archive/2026-11-25-live-workflow-tasks-waves-tracking.md`
- **Date / Statut :** `2026-11-26` — `superseded` *(absorbé dans `TASK-WF-03`, M5, `SPEC-WF-01`)*

---

## Contexte & Objectif
`state_writer.py` et `init_workspace.py` initialisent `"progress": "0/8"`, et ni `wave_runner.py` ni `review_pipeline.py` ne renseignent `progress`, `wave_id`, `wave_name` ou la liste des tâches dans `live_state.json` (et `wave_runner.py` n'écrit jamais sur l'atelier racine `effective_ws`). Cette task supprime le faux `"0/8"` et fait émettre la progression réelle par `wave_runner.py` et `review_pipeline.py`.

## Décisions figées
- **Suppression `"0/8"` :**
  - `state_writer.py::_default_state()` passe `"progress"` à `"0/0"` et ajoute `"wave_id": ""`, `"wave_name": ""`, `"tasks": []`.
  - `update_live_state()` accepte les kwargs optionnels rétrocompatibles `wave_id: Optional[str] = None`, `wave_name: Optional[str] = None`, `tasks: Optional[List[Dict[str, Any]]] = None` (chaque item `{id, title, repo, status, wave, wave_name}`).
  - `init_workspace.py::_render_live_state_json(mode)` conserve `"3/8"` uniquement pour `mode == "quickstart"` (`tests/test_validators.py:796`), et utilise `"0/0"` + `wave_id`, `wave_name`, `tasks` pour `mode == "full"`. Synchroniser octet pour octet `workspace-template/.agents/gravity-workflow/observability/live_state.json` (requis par `plugin_validator.py:346`).
- **Progression réelle `wave_runner.py` :**
  - Conserver la signature 3-tuple de `load_wave_plan()` et `resolve_wave_tasks()` (`(tasks, effective_ws, wave_label)`) pour rétrocompatibilité, en extrayant `wave_name` (depuis `plan_data.get("wave_name")` ou dérivé des titres) via helper dédié.
  - À l'initialisation de la vague (`0/total`), à chaque démarrage/fin de tâche (sous verrou ou état atomique mis à jour via `update_live_state`) et en clôture (`done/total`), écrire `progress`, `wave_id`, `wave_name`, `tasks[]` et `nodes` à la fois sur `effective_ws` (atelier racine) et sur `repo_root` (tâche locale `0/1` → `1/1`).
- **Progression réelle `review_pipeline.py` :**
  - Mettre à jour `progress` à chaque phase (`1/4` plan, `2/4` build, `3/4` review, `4/4` done — ou `/3` si `skip_separate_planner` vrai, et `done` sur `--no-verify`) avec une entrée `tasks[]` décrivant la tâche courante.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/observability/state_writer.py` *(code)*
  - `plugin/workflows/wave_runner.py` *(code)*
  - `plugin/workflows/review_pipeline.py` *(code)*
  - `plugin/scripts/init_workspace.py` *(code)*
  - `workspace-template/.agents/gravity-workflow/observability/live_state.json` *(template JSON — 5e fichier non-test/non-doc)*
  - `tests/test_sidecar_widget.py` *(test, non-code)*
  - `tests/test_wave_runner.py` *(test, non-code)*
  - `tests/test_validators.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code)*
- **Exclu :** `plugin/workflows/patch_apply.py` (délègue déjà `**kwargs`), `plugin/scripts/validators/plugin_validator.py`, `PROGRESS.md` (`8` étapes onboarding conservées).

## Ancres exactes
- `plugin/observability/state_writer.py::_default_state (~L226-L241, ~L261-L335)` — *passer `"progress"` par défaut à `"0/0"`, ajouter `wave_id`, `wave_name`, `tasks` dans `_default_state` et `update_live_state`.*
- `plugin/workflows/wave_runner.py::_run_single_task (~L181-L239, ~L444-L565, ~L588-L620)` — *préserver le 3-tuple de `load_wave_plan`/`resolve_wave_tasks`, résoudre `wave_name` et écrire `progress`, `wave_id`, `wave_name`, `tasks` sur `effective_ws` et `repo_root`.*
- `plugin/workflows/review_pipeline.py::_safe_update_live (~L116-L117, ~L226-L557)` — *émettre le vrai `progress` (`N/M`) et `tasks[]` à chaque transition planner/builder/reviewer/done/refused/timeout.*
- `plugin/scripts/init_workspace.py::_render_live_state_json (~L97-L123)` — *passer le mode `full` à `"0/0"` avec `wave_id`, `wave_name`, `tasks` tout en gardant `"3/8"` en `quickstart`.*
- `workspace-template/.agents/gravity-workflow/observability/live_state.json (~L1-L23)` — *synchroniser octet pour octet avec `_render_live_state_json("full")`.*
- `tests/test_sidecar_widget.py` — *vérifier défaut `"0/0"`, nouveaux champs `wave_id`/`wave_name`/`tasks`, tout en préservant `progress="3/8"` explicite.*
- `tests/test_wave_runner.py` — *vérifier que `wave_runner.py` et `review_pipeline.py` écrivent le vrai `progress`, `wave_name` et `tasks` dans `live_state.json` sur `effective_ws` et `repo_root`.*
- `tests/test_validators.py` — *vérifier parité `workspace-template/.../live_state.json` et conservation `quickstart` `"3/8"`.*
- `CHANGELOG.md` — *ajouter entrée `[Unreleased]` en worktree.*

## Invariants à respecter
- Branche **`dev`**, 100 % stdlib Python 3.10+, UTF-8 sans BOM + LF.
- Parité stricte `workspace-template/.agents/gravity-workflow/observability/live_state.json == _render_live_state_json("full")`.
- Rétrocompatibilité totale de `safe_update_live` et du 3-tuple `load_wave_plan` / `resolve_wave_tasks`.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `state_writer.py` et `init_workspace.py` (`full`) n'émettent plus `"0/8"` et supportent `wave_id`, `wave_name`, `tasks`.
- [ ] `wave_runner.py` et `review_pipeline.py` écrivent la vraie progression sur `effective_ws` et `repo_root`.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict && python3 plugin/scripts/validate.py --workspace workspace-template --strict && python3 plugin/scripts/test_unit.py && python3 -m unittest discover -s tests -v
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, résumé des tests ajoutés/passés, résultat exact des 4 vérifications et confirmation de l'entrée `CHANGELOG.md`.
