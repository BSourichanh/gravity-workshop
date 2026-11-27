# Task — `gravity-workflow` : Vue SPI-1 `health`, `wave_runner.py` fail-closed et `_shared.atomic_io`

- **Task ID :** `TASK-ARCH-02c`
- **Spec ID :** `SPEC-ARCH-02`
- **Spec source :** `specs/2026-11-27-ddd-boundaries-and-p1-hardening.md`
- **Acceptance Criteria Covered :** `AC-4`
- **Date / Statut :** `2026-11-27` — done *(commit `dev` : `09e486f`)*
- **Vague :** `1`
- **Nom de vague :** `Fournisseurs SPI-1 & durcissements P1 compagnons`
- **Dépôt cible :** `gravity-workflow` (../gravity-workflow)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Exposer `--view health` via `SPI-1` dans `gravity-workflow/plugin/scripts/dashboard_provider.py`, rendre `wave_runner.py::_check_expected_branch` strictement fail-closed avec re-vérification avant `apply_verified_patch`, et migrer les écritures restantes de `swarm_wave.py` et `patch_apply.py` vers `_shared.atomic_io`.

## Décisions figées
- Décision 1 : `dashboard_provider.py::get_health_view` vérifie en RO strict (et avec garde `is_symlink_or_junction`) `plugin/hooks.json` (et présence des scripts hooks référencés), `live_workspaces.json`, `workspaces/*/live_state.json`, `runs.jsonl` (JSONL valide via `_read_runs_summary_ro` sans ligne corrompue) et `profile.json`, puis retourne `{"ok": True, "status": "OK"|"WARN", "summary": "...", "warnings": [...]}` ; étendre `--view` à `("workflow", "health", "")` et déclarer `"health"` dans `plugin/config/module.json::dashboard.views`.
- Décision 2 : Mettre à jour `tests/test_sidecar_widget.py` (`~L179-L185`) pour attendre `["workflow", "health"]` et couvrir `--view health`.
- Décision 3 : `plugin/workflows/wave_runner.py::_check_expected_branch` devient strictement fail-closed (`proc.returncode != 0`, `not current` / `HEAD detached`, et `except (OSError, subprocess.SubprocessError)` retournent un message d'erreur explicite) ; réutiliser `worktree_ops._run_git` si cohérent ou conserver un appel borné fail-closed, et re-vérifier `_check_expected_branch` juste avant `apply_verified_patch` dans les 2 branches (`skip_verification` et `verdict == "PASS"` -> erreur / `APPLY_FAILED`).
- Décision 4 : Dans `plugin/workflows/swarm_wave.py` (`~L32-L36`) et `plugin/workflows/patch_apply.py` (`~L11-L16`), ajouter `str(PLUGIN_ROOT)` au `sys.path` pour importer `_shared.atomic_io` (`write_json_atomic`, `write_text_atomic`) et migrer `_save_state`, `extract_wave_diffs` et `_safe_save_verified_patch`.

## Périmètre (`<= 5` fichiers code/JSON hors tests/docs)
- **Inclus :**
  - `plugin/scripts/dashboard_provider.py` *(code, 1/5)*
  - `plugin/config/module.json` *(JSON manifeste, 2/5)*
  - `plugin/workflows/wave_runner.py` *(code, 3/5)*
  - `plugin/workflows/swarm_wave.py` *(code, 4/5)*
  - `plugin/workflows/patch_apply.py` *(code, 5/5)*
  - `tests/test_sidecar_widget.py`, `tests/test_wave_runner.py`, `tests/test_swarm_wave.py` *(tests, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code)*
- **Exclu :** `docs/*.md` (traités en Vague 4 par `TASK-DOC-02d`), `plugin/hooks/policy/`, `_shared/`.

## Ancres exactes
- `plugin/scripts/dashboard_provider.py::main (~L406-L434)` — *ajouter `get_health_view` RO, étendre `--view` et dispatcher `--view health`*
- `plugin/config/module.json (~L24-L30)` — *ajouter `"health"` dans `dashboard.views`*
- `plugin/workflows/wave_runner.py::_check_expected_branch (~L239-L253, ~L344-L392)` — *rendre `_check_expected_branch` fail-closed et re-vérifier avant `apply_verified_patch` dans les 2 branches de `_execute_in_worktree`*
- `plugin/workflows/swarm_wave.py::_save_state (~L32-L36, ~L171-L173, ~L298-L305)` — *ajouter `PLUGIN_ROOT` au `sys.path`, migrer `_save_state` (`write_json_atomic`) et l'écriture patch (`write_text_atomic`)*
- `plugin/workflows/patch_apply.py::_safe_save_verified_patch (~L11-L16, ~L75-L103)` — *ajouter `PLUGIN_ROOT` au `sys.path` et migrer l'écriture patch vers `write_text_atomic`*
- `tests/test_sidecar_widget.py (~L179-L185)` — *mettre à jour `dashboard.views` (`["workflow", "health"]`) et tester `--view health`*
- `tests/test_wave_runner.py (~L412-L806)` — *couvrir `_check_expected_branch` fail-closed (`HEAD detached`, erreur Git), dérive avant apply et `_safe_save_verified_patch` atomique/anti-symlink*
- `tests/test_swarm_wave.py (~L135-L281)` — *couvrir écritures atomiques/anti-symlink `_save_state` et `extract_wave_diffs`*
- `CHANGELOG.md (~L8-L69)` — *entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `dev`, 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF, `"python3"` dans `hooks.json`, `_shared/` intact, zéro contournement des garde-fous `PreToolUse`.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `dashboard_provider.py --view health --json` contrôle `hooks.json`, `live_workspaces.json`, `live_state.json`, `runs.jsonl` et `profile.json` en RO strict.
- [ ] `wave_runner.py::_check_expected_branch` échoue sur erreur Git, `HEAD detached` ou exception subprocess, et re-vérifie la branche avant chaque `apply_verified_patch`.
- [ ] `swarm_wave.py` et `patch_apply.py` utilisent exclusivement `_shared.atomic_io`.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 ../gravity/scripts/sync_shared.py --check --repos gravity-workflow && python3 plugin/scripts/validate.py --strict && python3 plugin/scripts/validate.py --workspace workspace-template --strict && agy plugin validate ./plugin --strict && python3 plugin/scripts/test_unit.py && python3 -m unittest discover -s tests -p "test_*.py"
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, résumé des tests ajoutés/passés, résultat exact des vérifications et confirmation de l'entrée `CHANGELOG.md`.
