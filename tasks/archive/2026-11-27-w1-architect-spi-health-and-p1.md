# Task — `gravity-architect` : Vue SPI-1 `health`, `_shared.atomic_io`, `waves.py` `Task ID` et `EXEC_SCRIPTS`

- **Task ID :** `TASK-ARCH-02a`
- **Spec ID :** `SPEC-ARCH-02`
- **Spec source :** `specs/2026-11-27-ddd-boundaries-and-p1-hardening.md`
- **Acceptance Criteria Covered :** `AC-3`
- **Date / Statut :** `2026-11-27` — done *(commit `dev` : `b046e7a`)*
- **Vague :** `1`
- **Nom de vague :** `Fournisseurs SPI-1 & durcissements P1 compagnons`
- **Dépôt cible :** `gravity-architect` (../gravity-architect)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Dotation de `gravity-architect` du point de terminaison `SPI-1` `--view health` afin de supprimer l'inspection directe de `$GRAVITY_HOME/architect/ateliers.json` depuis `gravity/plugin/core/doctor.py`, accompagnée des durcissements P1 identifiés lors de l'audit : délégation de `io_utils.py::write_utf8` et `default_architect_home` vers `_shared.{atomic_io,path_safety}`, validation explicite de `Task ID` dans `waves.py::validate_waves` (`Porte 1`), et ajout de `"scripts/dashboard_provider.py"` dans `install.py::EXEC_SCRIPTS`.

## Décisions figées
- Décision 1 : `dashboard_provider.py::get_health_view` s'exécute en RO strict (`0` écriture), vérifie `is_symlink_or_junction` sur `architect_home` et `ateliers.json` via `_resolve_raw_architect_home` et `_load_registered_ateliers_ro` / `_has_atelier_markers`, et retourne `{"ok": True, "status": "OK"|"WARN", "summary": "...", "warnings": [...]}` en parité stricte avec `doctor.py` (`ateliers.json` absent -> `WARN` `"ateliers.json absent"` ; `0` atelier valide -> `WARN` `"0 atelier valide"` ; `N > 0` -> `OK` `f"{N} atelier(s) valide(s)"`).
- Décision 2 : `tests/test_dashboard_provider.py` (`~L347`) contrôle actuellement `< 550` L (fichier à `538` L) et `views == ["architect"]` (`~L356`). Garder `dashboard_provider.py` compact (si `>= 550` L, relever le seuil du test `L347` à `650` L, toujours strictement `< 800` L) et mettre à jour `L356` pour `["architect", "health"]`.
- Décision 3 : `plugin/core/io_utils.py` insère `PLUGIN_ROOT` dans `sys.path` si absent, délègue `write_utf8` à `_shared.atomic_io.write_text_atomic` (`fsync`, UTF-8 sans BOM, LF, retries Windows `WinError 5/32/33`, rejet symlink) et `default_architect_home` à `_shared.path_safety.safe_home_dir()`, tout en restant `<= 650` L.
- Décision 4 : `plugin/core/waves.py::validate_waves` (`if spec_active:`) vérifie `task_id = str(task.get("task_id") or "").strip()` (erreur si vide, et erreur si `Task ID` dupliqué intra-lot), tout en restant `<= 650` L. Adapter `_make_task` (`tests/test_waves.py:~L20-L57`) et `test_fail_closed_spec_traceability_validation` (`~L460-L510`).
- Décision 5 : Ajouter `"scripts/dashboard_provider.py"` à `install.py::EXEC_SCRIPTS`.

## Périmètre (`<= 5` fichiers code/JSON hors tests/docs)
- **Inclus :**
  - `plugin/scripts/dashboard_provider.py` *(code, 1/5)*
  - `plugin/config/module.json` *(JSON manifeste, 2/5)*
  - `plugin/core/io_utils.py` *(code, 3/5)*
  - `plugin/core/waves.py` *(code, 4/5)*
  - `install.py` *(code, 5/5)*
  - `tests/test_dashboard_provider.py`, `tests/test_waves.py`, `tests/test_core_structure.py` *(tests, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code)*
- **Exclu :** `plugin/rules/AGENTS.md`, `plugin/templates/*.md` (traités en Vague 4 par `TASK-DOC-02c`), `_shared/`.

## Ancres exactes
- `plugin/scripts/dashboard_provider.py::main (~L498-L534)` — *ajouter `get_health_view` RO, étendre `--view` à `("architect", "health")` et dispatcher `args.view == "health"`*
- `plugin/config/module.json (~L30-L36)` — *ajouter `"health"` dans `dashboard.views`*
- `plugin/core/io_utils.py::write_utf8 (~L62-L81, ~L191-L205)` — *ajouter import `_shared.{atomic_io,path_safety}`, déléguer `write_utf8` à `write_text_atomic` et `default_architect_home` à `safe_home_dir`*
- `plugin/core/waves.py::validate_waves (~L341-L373)` — *valider la présence et l'unicité de `task_id` (`Task ID`) quand `spec_active` est vrai*
- `install.py::EXEC_SCRIPTS (~L20-L26)` — *ajouter `"scripts/dashboard_provider.py"`*
- `tests/test_dashboard_provider.py (~L341-L362)` — *couvrir `--view health` (OK, absent, 0 valide, symlink) et actualiser le contrat `dashboard.views` / budget ligne*
- `tests/test_waves.py (~L20-L57, ~L460-L510)` — *ajouter `task_id` à `_make_task` et couvrir rejet `Task ID` manquant/dupliqué*
- `tests/test_core_structure.py (~L56-L125)` — *vérifier `scripts/dashboard_provider.py` dans `EXEC_SCRIPTS` et délégation `_shared.atomic_io`*
- `CHANGELOG.md (~L8-L15)` — *entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `dev`, 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF, `_shared/` intact (projection RO depuis `gravity`), budget `io_utils.py <= 650` L et `waves.py <= 650` L.
- Zéro modification directe dans `../gravity*` hors worktree.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `dashboard_provider.py --view health --json` respecte le contrat `{"ok": true, "status": "OK"|"WARN", "summary": "...", "warnings": [...]}` en RO strict et `module.json` déclare `"health"`.
- [ ] `io_utils.py::write_utf8` délègue à `_shared.atomic_io.write_text_atomic` et `default_architect_home` à `_shared.path_safety.safe_home_dir`.
- [ ] `waves.py::validate_waves` rejette un `Task ID` manquant ou dupliqué quand `spec_active` est actif.
- [ ] `"scripts/dashboard_provider.py"` est présent dans `install.py::EXEC_SCRIPTS`.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 ../gravity/scripts/sync_shared.py --check --repos gravity-architect && python3 plugin/scripts/validate.py --strict && agy plugin validate ./plugin --strict && python3 -m unittest discover -s tests -p "test_*.py"
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, résumé des tests ajoutés/passés, résultat exact des vérifications et confirmation de l'entrée `CHANGELOG.md`.
