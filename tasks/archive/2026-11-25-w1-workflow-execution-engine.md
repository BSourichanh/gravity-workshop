# Task — `gravity-workflow` : Réglage `execution_engine="swarm"` par défaut dans `profile_engine`

- **Vague :** `3`
- **Dépôt cible :** `gravity-workflow` (`../gravity-workflow`)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`
- **Spec source :** `specs/2026-11-25-swarm-default-orchestration-v1.md`
- **Date / Statut :** `2026-11-25` — `done`

---

## Contexte & Objectif
Basculer le moteur d'exécution par défaut de `gravity-workflow` vers `swarm` au niveau de la configuration (`execution_engine: "swarm"` par défaut, valeurs autorisées `"swarm" | "run_workflow"`), avec exposition dans `profile_engine.py` (constantes, sanitisation, `get_active_preset`, `update_profile_settings`, `format_status`, CLI `--engine`), fallback `patch_apply.py`, validation `workspace_validator.py`, parité des modèles `profile.json` et couverture unitaire.

## Décisions figées
- Décision 1 : `DEFAULT_EXECUTION_ENGINE = "swarm"`, `VALID_EXECUTION_ENGINES = ("swarm", "run_workflow")`. `run_workflow` reste disponible en opt-in via `--engine run_workflow` ou `execution_engine_override` et demeure le moteur de `/gravity-workflow evals`.
- Rétrocompatibilité stricte : tout `profile.json` v2 existant dépourvu de la clé `execution_engine` est assaini vers `"swarm"` sans erreur ; toute valeur invalide est rejetée en CLI/update et assainie vers `"swarm"` au chargement.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :** `plugin/observability/profile_engine.py`, `plugin/workflows/patch_apply.py`, `plugin/scripts/validators/workspace_validator.py`, `plugin/templates/.agents/gravity-workflow/profile.json`, `workspace-template/.agents/gravity-workflow/profile.json`, `tests/test_profile_engine.py`, `CHANGELOG.md`.
- **Exclu :** création de `swarm_wave.py` et mise à jour des skills/docs (Vague 2), modification de `plugin/scripts/validators/plugin_validator.py` ou `evals/`, aucun `git commit`/`push`/`tag`.

## Ancres exactes
- `plugin/observability/profile_engine.py::default_profile,normalize_execution_engine,_sanitize_profile,get_active_preset,update_profile_settings,format_status,main (~L38-L56, ~L109-L290, ~L315-L382, ~L465-L642, ~L929-L938, ~L1095-L1220)` — ajouter `VALID_EXECUTION_ENGINES = ("swarm", "run_workflow")` et `DEFAULT_EXECUTION_ENGINE = "swarm"`, `normalize_execution_engine`, `"execution_engine": DEFAULT_EXECUTION_ENGINE` dans `default_profile()`, sanitisation dans `_sanitize_profile()`, `execution_engine_override` + `preset["execution_engine"]` dans `get_active_preset()`, `execution_engine` dans `update_profile_settings()` et `format_status()`, et flag `--engine` sur `p_set` dans `main()`.
- `plugin/workflows/patch_apply.py::load_level_preset_for_ws (~L756-L798)` — ajouter `"execution_engine": "swarm"` au dictionnaire `fallback`.
- `plugin/scripts/validators/workspace_validator.py::_validate_gravity_project_state (~L193-L254)` — valider `"execution_engine"` (`in {"swarm", "run_workflow"}`) s'il est présent dans `profile.json`.
- `plugin/templates/.agents/gravity-workflow/profile.json (~L1-L31)` — ajouter `"execution_engine": "swarm"` (aligné exactement avec `default_profile()`).
- `workspace-template/.agents/gravity-workflow/profile.json (~L1-L31)` — ajouter `"execution_engine": "swarm"` (strictement identique octet par octet au fichier dans `plugin/templates/`).
- `tests/test_profile_engine.py::TestProfileEngine (~L22-L301)` — ajouter `"execution_engine"` dans `expected_keys` de `test_three_profiles_no_dead_keys_ab_overrides_and_allow_pro_fallback` (`~L64-L153`) et tester défaut `"swarm"`, CLI `--engine run_workflow` / `--engine swarm`, rejet valeur invalide et rétrocompatibilité d'un profil sans clé `execution_engine`.
- `CHANGELOG.md (~L8-L57)` — ajouter une entrée sous `## [Unreleased]` (`### Changed`).

## Invariants à respecter
- Branche `dev` uniquement ; 0 `git commit`, 0 `git push`, 0 `tag`.
- 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF `\n`, parité octet par octet `plugin/templates/` ↔ `workspace-template/` et égalité stricte `profile.json` == `default_profile()` (vérifiée par `tests/test_validators.py`).
- Préserver toutes les signatures existantes de `profile_engine.py` et `load_level_preset_for_ws()`.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `default_profile()` et `get_active_preset()` retournent `execution_engine == "swarm"` par défaut.
- [ ] `profile_engine.py set --workspace . --engine run_workflow --json` persiste `run_workflow`, et une valeur invalide échoue proprement.
- [ ] `plugin/templates/.agents/gravity-workflow/profile.json` et `workspace-template/.agents/gravity-workflow/profile.json` sont identiques octet par octet et égaux à `default_profile()`.
- [ ] Commandes passées avec 0 erreur :
  ```powershell
  python plugin/scripts/validate.py --strict
  python plugin/scripts/validate.py --workspace workspace-template --strict
  python plugin/scripts/test_unit.py
  ```

## Retour attendu pour l'atelier
Mode `caveman ultra` : fournir `changed_files` (`1..20`), sortie exacte des 3 commandes de validation/tests et entrée `CHANGELOG.md` proposée.
