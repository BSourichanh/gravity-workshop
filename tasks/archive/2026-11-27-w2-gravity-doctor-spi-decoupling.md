# Task — `gravity` : Découplage `doctor` via `SPI-1` (`health`) et séparation adapteur CLI

- **Task ID :** `TASK-ARCH-02d`
- **Spec ID :** `SPEC-ARCH-02`
- **Spec source :** `specs/2026-11-27-ddd-boundaries-and-p1-hardening.md`
- **Acceptance Criteria Covered :** `AC-1`
- **Date / Statut :** `2026-11-27` — done *(commit `dev` : `337fd87`)*
- **Vague :** `2`
- **Nom de vague :** `Découplage Core doctor & CLI`
- **Dépôt cible :** `gravity` (../gravity)
- **Branche attendue :** `dev`
- **Dépendances :** `2026-11-27-w1-architect-spi-health-and-p1, 2026-11-27-w1-metrics-spi-health-and-live-meta, 2026-11-27-w1-workflow-spi-health-and-p1`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Éliminer les fuites de *Bounded Contexts* et l'inversion de dépendance `core -> dashboard` dans `gravity/plugin/core/doctor.py` : supprimer toute inspection directe des fichiers internes de `architect`, `metrics` et `workflow` au profit de la vue `SPI-1` `--view health` (timeout `5s`, repli générique sûr), injecter `overview_fn` et `health_provider_fn` depuis l'adapteur CLI `init_env.py`, et extraire tous les `print()` directs de `doctor.py` et `overview.py` vers `init_env.py`.

## Décisions figées
- Décision 1 : Supprimer `_is_valid_atelier_dir`, `_inspect_architect_ateliers_ro`, `_validate_jsonl_ro`, `_inspect_metrics_health_ro`, `_check_json_dict_ro` et `_inspect_workflow_health_ro` dans `plugin/core/doctor.py`. `core/` ne doit importer ni `dashboard.api` ni `dashboard.providers.spi` : `_inspect_module_health_ro` et `_collect_doctor_warnings` acceptent un callback optionnel `health_provider_fn` injecté depuis `init_env.py` (qui appelle `spi.invoke_dashboard_provider(mod_id, view="health", timeout_s=5.0, ...)`). Si `health_provider_fn` est `None`, si `"health"` n'est pas déclaré dans `dashboard.views` ou si `spi_fallback` est vrai, appliquer uniquement le repli générique sûr (`home présent` / `home non initialisé` / symlink) sans lire de fichiers internes du compagnon.
- Décision 2 : `doctor.py::run_dashboard_diagnostic` supprime `from dashboard import api as dashboard_api` (`L493`) et accepte `overview_fn: Optional[Callable[..., dict[str, Any]]] = None` (injecté par `init_env.py` ; si `None`, retourne un diagnostic sûr `warnings` sans importer `dashboard`).
- Décision 3 : Remplacer `print_migration_plan_report` / `print_dashboard_report` (`doctor.py`) et `print_guide_report` (`overview.py`) par des fonctions pures `format_migration_plan_report`, `format_dashboard_report` et `format_guide_report` retournant `str` (`0` appel `print()` dans `plugin/core/{doctor,overview}.py`). `plugin/scripts/init_env.py` imprime les chaînes retournées dans `_print_human_report` et conserve les wrappers `_print_dashboard_report`, `_print_guide_report`, `_print_migration_plan_report` pour compatibilité avec les tests existants.
- Décision 4 : Propager `gravity_home`, `plugin_roots`, `home_dir` et `health_provider_fn` depuis `init_env.py` vers `overview.py::run_overview_mode` et `doctor.py::_collect_doctor_warnings`.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/core/doctor.py` *(code, 1/3)*
  - `plugin/core/overview.py` *(code, 2/3)*
  - `plugin/scripts/init_env.py` *(code, 3/3)*
  - `tests/test_init_env.py`, `tests/test_dashboard_providers.py`, `tests/test_migration_plan.py` *(tests, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code)*
- **Exclu :** `plugin/dashboard/providers/live_provider.py` et `live_progress.py` (traités en Vague 3 par `TASK-ARCH-02e`), `docs/*.md` (Vague 4).

## Ancres exactes
- `plugin/core/doctor.py::_inspect_module_health_ro (~L174-L196, ~L225-L245, ~L310-L444, ~L487-L535)` — *supprimer lectures internes des 3 contextes + import `dashboard.api` + `print()`, déléguer santé via `health_provider_fn` (`5s`) + repli générique, injecter `overview_fn` dans `run_dashboard_diagnostic`, exposer `format_migration_plan_report` et `format_dashboard_report`*
- `plugin/core/overview.py::print_guide_report (~L94-L124, ~L150-L198, ~L242-L245)` — *remplacer `print_guide_report` par `format_guide_report -> str` (`0` `print()`) et propager `health_provider_fn` dans `run_overview_mode`*
- `plugin/scripts/init_env.py::run_environment (~L18-L48, ~L67-L86, ~L149-L152, ~L190-L215)` — *injecter `dashboard_api.get_overview` et `spi.invoke_dashboard_provider(..., view="health", timeout_s=5.0)`, imprimer `format_*` et préserver les wrappers `_print_*_report`*
- `tests/test_init_env.py (~L399-L548, ~L672-L718, ~L789-L836)` — *migrer les tests santé `architect`/`metrics`/`workflow` sur stubs SPI-1 `--view health`, tester repli générique et vérifier l'absence d'import `dashboard` dans `core/`*
- `tests/test_dashboard_providers.py (~L741-L779)` — *adapter/couvrir `doctor.run_dashboard_diagnostic` avec `overview_fn` injecté et `overview_fn=None`*
- `tests/test_migration_plan.py (~L172-L237)` — *couvrir `format_migration_plan_report` et sortie humaine CLI*
- `CHANGELOG.md (~L6-L25)` — *entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `dev`, 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF, `0` import `dashboard.*` dans `plugin/core/`, `0` `print()` dans `doctor.py`/`overview.py`, `shared/gravity_shared/` intact.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `doctor.py` ne contient plus aucune lecture de `ateliers.json`, `history.jsonl`, `METRICS.md`, `hooks.json`, `live_workspaces.json`, `live_state.json` ou `runs.jsonl`, ni aucun import `dashboard` ni appel `print()`.
- [ ] `overview.py` ne contient plus aucun appel `print()`.
- [ ] `init_env.py` injecte `overview_fn` et `health_provider_fn` (`SPI-1` `--view health`, timeout `5s`) et gère l'affichage stdout.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 scripts/sync_shared.py --check --repos gravity && python3 plugin/scripts/validate.py --strict && agy plugin validate ./plugin --strict && python3 -m unittest discover -s tests -p "test_*.py"
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, résumé des tests ajoutés/passés, résultat exact des vérifications et confirmation de l'entrée `CHANGELOG.md`.
